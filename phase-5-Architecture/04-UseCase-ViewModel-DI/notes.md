# Phase 5 — Architecture: Wiring a UseCase into a ViewModel (Manual DI, then Hilt)

> **Next step after Topic 3 (proposed):** Take the `LikePostUseCase` from Topic 3 and actually get it into a `FeedViewModel` — first by hand, so the wiring is visible, then with Hilt, so the wiring disappears.
>
> **Proposed path (to confirm at push time):** `phase-5-Architecture/04-UseCase-ViewModel-DI/notes.md`
>
> **Prerequisites:** Topic 2 (Repository Pattern), Topic 3 (UseCases and Clean Architecture), Kotlin classes and interfaces, suspend functions, and Compose state from Phases 1–3.
>
> **Learning outcome:** Wire a UseCase into a ViewModel with manual dependency injection, then with Hilt; explain what each approach hides and what it costs; and keep the ViewModel testable in both cases.

## Table of Contents

1. [Why the ViewModel cannot just `LikePostUseCase()` itself](#1-why-the-viewmodel-cannot-just-likepostusecase-itself)
2. [Manual DI, step 1: build the graph in one place](#2-manual-di-step-1-build-the-graph-in-one-place)
3. [Manual DI, step 2: a ViewModelFactory](#3-manual-di-step-2-a-viewmodelfactory)
4. [Manual DI, step 3: using it from the UI](#4-manual-di-step-3-using-it-from-the-ui)
5. [What manual DI costs you](#5-what-manual-di-costs-you)
6. [Hilt, step 1: the application and the entry point](#6-hilt-step-1-the-application-and-the-entry-point)
7. [Hilt, step 2: providing the repositories](#7-hilt-step-2-providing-the-repositories)
8. [Hilt, step 3: the ViewModel, with no factory in sight](#8-hilt-step-3-the-viewmodel-with-no-factory-in-sight)
9. [Manual DI vs Hilt, side by side](#9-manual-di-vs-hilt-side-by-side)
10. [Testing in both worlds](#10-testing-in-both-worlds)
11. [Common mistakes](#11-common-mistakes)
12. [Practice and knowledge check](#12-practice-and-knowledge-check)
13. [Interview answer and checkpoint](#13-interview-answer-and-checkpoint)
14. [Official references](#14-official-references)

---

## 1. Why the ViewModel cannot just `LikePostUseCase()` itself

Topic 3 ended with this ViewModel:

```kotlin
class FeedViewModel(
    private val likePost: LikePostUseCase
) : ViewModel()
```

That constructor parameter is the whole problem DI solves. A `ViewModel` is not created by your code — it is created by the framework, which only knows how to call a no-argument constructor. If the ViewModel builds its own UseCase, it also has to build the two repositories, and those build a database and a network client, and suddenly the ViewModel knows about Room and Retrofit — exactly the dependencies Topic 3 said the UI layer must not know about.

Dependency injection is the boring answer to that problem: something outside the ViewModel builds the graph, and hands the finished pieces in through the constructor. The ViewModel stays ignorant of where its dependencies came from. The only question is who that "something" is: code you write by hand, or a framework.

The snippets below are teaching snippets, not a complete runnable Android project. They reuse Topic 3's `LikePostUseCase`, `PostRepository`, and `AnalyticsRepository` contracts.

## 2. Manual DI, step 1: build the graph in one place

Manual DI starts with a container — one class that knows how to build everything, in dependency order, and nothing else:

```kotlin
interface AppContainer {
    val postRepository: PostRepository
    val analyticsRepository: AnalyticsRepository
    val likePostUseCase: LikePostUseCase
}

class DefaultAppContainer : AppContainer {
    // Data sources first (Room DAO, Retrofit API) — omitted here,
    // they are the leaves of the graph from Topic 2.
    override val postRepository: PostRepository =
        DefaultPostRepository(/* data sources */)
    override val analyticsRepository: AnalyticsRepository =
        DefaultAnalyticsRepository(/* data sources */)

    // The UseCase is built from the repositories, once, here.
    override val likePostUseCase: LikePostUseCase =
        LikePostUseCase(postRepository, analyticsRepository)
}
```

The `Application` class owns the container, so it lives as long as the app does:

```kotlin
class MyApplication : Application() {
    val container: AppContainer = DefaultAppContainer()
}
```

Two rules make this work:

- Build order follows dependency order: data sources, then repositories, then UseCases. If a constructor needs something, that something must already exist above it.
- The container holds interfaces, not implementations, in its public surface. The ViewModel will only ever see `LikePostUseCase`, never `DefaultPostRepository`.

## 3. Manual DI, step 2: a ViewModelFactory

The framework creates ViewModels, so you give it a factory that knows how to create yours:

```kotlin
class FeedViewModelFactory(
    private val likePost: LikePostUseCase
) : ViewModelProvider.Factory {
    @Suppress("UNCHECKED_CAST")
    override fun <T : ViewModel> create(modelClass: Class<T>): T {
        if (modelClass.isAssignableFrom(FeedViewModel::class.java)) {
            return FeedViewModel(likePost) as T
        }
        throw IllegalArgumentException("Unknown ViewModel class")
    }
}
```

Read it by responsibility:

- The factory's only job is construction. It holds no state, makes no decisions, and knows nothing about screens.
- The unchecked cast is the price of the framework's generic `create` API — the `isAssignableFrom` check is what makes it safe in practice.
- One factory per ViewModel is the honest manual-DI shape. A shared "god factory" with a `when` over every ViewModel in the app is the first sign the graph has outgrown manual DI (see Section 5).

## 4. Manual DI, step 3: using it from the UI

From an Activity, the wiring is explicit — you can trace every object by hand:

```kotlin
class FeedActivity : ComponentActivity() {
    private val viewModel: FeedViewModel by viewModels {
        val container = (application as MyApplication).container
        FeedViewModelFactory(container.likePostUseCase)
    }
}
```

In Compose, the same factory is passed to `viewModel()`:

```kotlin
@Composable
fun FeedScreen(factory: ViewModelProvider.Factory) {
    val viewModel: FeedViewModel = viewModel(factory = factory)
    // Render viewModel.uiState, forward clicks to viewModel.onLikeClicked(...)
}
```

Nothing is hidden here. That is manual DI's main virtue, and its main cost: every screen repeats the same three lines, and every new dependency means editing the container, the factory, and the call site.

## 5. What manual DI costs you

Manual DI is the right first step because it teaches the graph. It stops being the right step when:

- The container grows to dozens of entries and the build order becomes fragile — one reordering breaks a constructor somewhere else.
- Every ViewModel needs its own factory, and the factories start to look identical except for one parameter.
- Scoping gets hard: "one instance per app" is easy (a `val` in the container), but "one instance per screen" or "per logged-in user" needs hand-written lifecycle code.
- Testing is still easy — you just construct the ViewModel with fakes (Section 10) — but production wiring is repetitive.

That repetition is what a DI framework automates. It does not change the architecture: the layers, the dependency rule, and the UseCase from Topic 3 are all exactly the same. Only the plumbing moves.

## 6. Hilt, step 1: the application and the entry point

Hilt is Google's DI framework for Android, built on Dagger. Three annotations do most of the work. First, the application:

```kotlin
@HiltAndroidApp
class MyApplication : Application()
```

Second, the entry point — any Android class that wants injected fields must be marked:

```kotlin
@AndroidEntryPoint
class FeedActivity : ComponentActivity() { /* ... */ }
```

Forgetting `@AndroidEntryPoint` is the single most common Hilt mistake: the app compiles, then crashes at runtime when injection is attempted, because Hilt never generated the code for that class. If injection silently does nothing, check the annotation first.

## 7. Hilt, step 2: providing the repositories

Hilt needs to know how to build each interface's implementation. A module provides them, installed in the component whose lifetime matches the object — `SingletonComponent` for app-wide singletons:

```kotlin
@Module
@InstallIn(SingletonComponent::class)
object RepositoryModule {

    @Provides
    @Singleton
    fun providePostRepository(
        /* data sources as parameters — Hilt builds those too */
    ): PostRepository = DefaultPostRepository(/* ... */)

    @Provides
    @Singleton
    fun provideAnalyticsRepository(
        /* data sources */
    ): AnalyticsRepository = DefaultAnalyticsRepository(/* ... */)
}
```

Two details worth naming:

- `@Provides` is for construction you write yourself. If the implementation's constructor is already annotated `@Inject`, `@Binds` (in an abstract module) is the shorter form — it says "when someone asks for this interface, use this implementation" without a function body.
- `@Singleton` here means one instance for the whole app, matching the container `val` from Section 2. Scope annotations are how Hilt answers the scoping problem manual DI leaves to you.

The UseCase itself needs no module entry if its constructor is `@Inject`-annotated — Hilt builds it from the repositories automatically:

```kotlin
class LikePostUseCase @Inject constructor(
    private val postRepository: PostRepository,
    private val analyticsRepository: AnalyticsRepository
) { /* same invoke() as Topic 3 */ }
```

## 8. Hilt, step 3: the ViewModel, with no factory in sight

With Hilt, the ViewModel declares its dependencies and Hilt generates the factory:

```kotlin
@HiltViewModel
class FeedViewModel @Inject constructor(
    private val likePost: LikePostUseCase
) : ViewModel() {
    fun onLikeClicked(postId: String) {
        // Launch the UseCase, then expose the resulting screen state.
    }
}
```

And the UI just asks for the ViewModel, with no factory argument at all:

```kotlin
@Composable
fun FeedScreen(viewModel: FeedViewModel = hiltViewModel()) {
    // Render viewModel.uiState, forward clicks to viewModel.onLikeClicked(...)
}
```

Compare this with Section 4: the container, the factory class, and the factory call site are all gone. What remains is the same constructor, the same UseCase, and the same dependency rule — Hilt only removed the plumbing, not the architecture.

## 9. Manual DI vs Hilt, side by side

| Question | Manual DI | Hilt |
|---|---|---|
| Who builds the graph? | Your container class, in code you can read | Generated code, from annotations |
| Who creates the ViewModel? | Your factory, passed explicitly | A generated factory, behind `hiltViewModel()` |
| Cost of a new dependency | Edit container, factory, call site | Add a constructor parameter (and a `@Provides` if it is an interface) |
| Scoping | Hand-written, easy for app-wide, fiddly otherwise | Scope annotations (`@Singleton`, activity/viewmodel-scoped components) |
| Build-time feedback | Compiler checks your container code | Annotation processing fails the build on a missing binding |
| Learning curve | Almost none — it is just constructors | Annotations, components, modules, and generated-code debugging |
| When it fits | Small apps, learning, or a graph you want fully visible | Larger apps, many ViewModels, or scoping beyond app-wide |

The rule of thumb from Topic 3 applies again: add the framework when the manual version's repetition is the actual problem, not before. Starting with manual DI is not wasted work — it is how you understand what Hilt is doing for you, which is how you debug it when a binding is missing.

## 10. Testing in both worlds

Testing is where manual DI's simplicity pays off, and where Hilt needs one extra concept.

Manual DI — construct the ViewModel directly with fakes, no framework at all:

```kotlin
val viewModel = FeedViewModel(
    likePost = LikePostUseCase(FakePostRepository(), FakeAnalyticsRepository())
)
// Call onLikeClicked, assert the fakes recorded the like and the interaction.
```

Hilt — for a plain ViewModel unit test, do exactly the same thing: construct it by hand with fakes. Hilt is for production wiring, not for unit tests. Only an instrumentation test that needs the real graph uses `@HiltAndroidTest` and a test application, and that is a later topic, not a requirement for testing a ViewModel.

The principle survives both: a ViewModel that takes its dependencies in its constructor is testable. A ViewModel that builds its own dependencies, or reaches for a global singleton, is not.

## 11. Common mistakes

| Mistake | What actually happens |
|---|---|
| ViewModel builds its own UseCase or repository | The UI layer now depends on data sources; the ViewModel cannot be tested with fakes without a database or network. |
| Reaching for `(application as MyApplication).container` inside the ViewModel | Same problem, hidden one level deeper — the ViewModel still chooses its own dependencies. |
| Forgetting `@AndroidEntryPoint` on the Activity/Fragment | Injection never runs; the crash or missing dependency shows up at runtime, not compile time. |
| Forgetting `@HiltViewModel` / `@Inject` on the ViewModel constructor | Hilt cannot generate the factory, and the build fails with a missing-binding error. |
| Two `@Provides` functions returning the same type with no qualifier | Hilt cannot choose between them; add a `@Qualifier` or remove one binding. |
| Using Hilt in a unit test where a hand-built ViewModel would do | Slower tests, more setup, no benefit — construct the ViewModel directly. |
| Treating Hilt as architecture | Hilt wires objects; it does not decide layers. A UseCase in the wrong layer is still wrong with Hilt. |

## 12. Practice and knowledge check

### Exercise 1: Trace the construction

Starting from `FeedScreen`, list every object that must exist before `FeedViewModel` can be created, in build order, for (a) manual DI and (b) Hilt. Which steps disappear in (b), and which steps are still there, just generated?

<details>
<summary>Suggested answer</summary>

(a) Data sources → `PostRepository` and `AnalyticsRepository` → `LikePostUseCase` → `FeedViewModelFactory` → `FeedViewModel`. The Activity/Compose call site performs the factory step explicitly.
(b) The same chain, except the factory is generated from `@HiltViewModel` + `@Inject`, and the repositories come from the module instead of the container. Nothing in the chain disappears — only the hand-written plumbing does.

</details>

### Exercise 2: Decide manual or Hilt

For each case, say which approach fits, and why:

1. A two-screen learning app with one UseCase.
2. An app with twenty ViewModels, several per-screen scopes, and a team adding features weekly.
3. A ViewModel unit test for the like rule.

<details>
<summary>Suggested answer</summary>

1. Manual DI — the graph is tiny, the wiring is visible, and a framework adds learning cost with no repetition to remove.
2. Hilt — the repetition and scoping are the actual problem now, and generated factories remove a whole class of boilerplate.
3. Neither framework is needed — construct the ViewModel directly with fake repositories, in both worlds.

</details>

### Knowledge check

<details>
<summary>Why can't the framework just call a ViewModel's constructor with arguments?</summary>

The framework creates ViewModels and only knows a no-argument constructor. A factory — hand-written or Hilt-generated — is how a ViewModel with constructor dependencies gets created.

</details>

<details>
<summary>What does Hilt change about the architecture from Topic 3?</summary>

Nothing about the layers or the dependency rule. It only automates the plumbing: the container, the factory, and the call site. The UseCase, repositories, and ViewModel keep the same responsibilities.

</details>

<details>
<summary>When is manual DI the right choice, even though Hilt exists?</summary>

When the graph is small enough that hand-written wiring is readable, not repetitive — typically while learning, or in a small app. Add Hilt when repetition or scoping becomes the real cost.

</details>

## 13. Interview answer and checkpoint

> A ViewModel cannot build its own dependencies, because the framework creates it and only knows a no-argument constructor — so something outside it must supply them. With manual DI, an Application-owned container builds repositories and UseCases in dependency order, and a ViewModelFactory hands the UseCase to the ViewModel. Hilt automates that same plumbing: `@HiltAndroidApp` and `@AndroidEntryPoint` mark the injection points, a `@Module` provides the repository implementations, and `@HiltViewModel` with an `@Inject` constructor lets Hilt generate the factory, so the UI just calls `hiltViewModel()`. The architecture does not change — only the plumbing does — and in both cases the ViewModel stays testable because its dependencies arrive through its constructor.

Before continuing, make sure you can:

- [ ] Explain why a ViewModel with constructor parameters needs a factory.
- [ ] Build a manual DI container and factory for `LikePostUseCase`, in dependency order.
- [ ] Convert that wiring to Hilt: application annotation, entry point, module, and `@HiltViewModel`.
- [ ] Explain what `@Singleton` means, and what happens with two unqualified bindings for one type.
- [ ] Test a ViewModel with fake repositories, without any DI framework.
- [ ] Decide, with reasons, whether a given app should use manual DI or Hilt.

**Next learning step:** Apply DI to a second feature end to end, or continue Phase 5 with the next architecture topic in the roadmap — whichever the roadmap lists after DI.

## 14. Official references

- [Guide to app architecture — UI layer and ViewModel](https://developer.android.com/topic/architecture) — responsibilities and boundaries.
- [Manual dependency injection](https://developer.android.com/training/dependency-injection/manual) — containers, factories, and scoping by hand.
- [Dependency injection with Hilt](https://developer.android.com/training/dependency-injection/hilt-android) — `@HiltAndroidApp`, `@AndroidEntryPoint`, `@HiltViewModel`, modules, and scopes.
- [ViewModel overview](https://developer.android.com/topic/libraries/architecture/viewmodel) — ViewModel creation and lifetime, from Topic 1.

[Back to the course roadmap](../../README.md)

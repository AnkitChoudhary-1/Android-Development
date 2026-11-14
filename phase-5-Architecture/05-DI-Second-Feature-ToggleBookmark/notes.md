# Phase 5 — Architecture: Applying DI to a Second Feature (ToggleBookmark)

> **Next step after Topic 4 (first option in that note):** Apply DI to a second feature end to end, instead of stopping at one worked example.
>
> **What this is:** A practice follow-up to Topic 4, not a new roadmap topic. It reuses Topic 4's graph — the same `PostRepository` and `AnalyticsRepository` — for a second rule, so the point is the repetition, not a new concept.
>
> **Prerequisites:** Topic 2 (Repository Pattern), Topic 3 (UseCases and Clean Architecture), Topic 4 (Wiring a UseCase into a ViewModel — manual DI, then Hilt).
>
> **Learning outcome:** Add a second UseCase to an existing DI graph in both worlds — manual and Hilt — and explain what grows, what stays the same, and where manual DI starts to hurt.

## Table of Contents

1. [The second rule: ToggleBookmark](#1-the-second-rule-togglebookmark)
2. [Manual DI: what you add](#2-manual-di-what-you-add)
3. [Hilt: what you add — and what you don't](#3-hilt-what-you-add--and-what-you-dont)
4. [Side by side: first feature vs second feature](#4-side-by-side-first-feature-vs-second-feature)
5. [Testing the second feature](#5-testing-the-second-feature)
6. [Common mistakes](#6-common-mistakes)
7. [Practice and knowledge check](#7-practice-and-knowledge-check)
8. [Interview answer and checkpoint](#8-interview-answer-and-checkpoint)
9. [Official references](#9-official-references)

---

## 1. The second rule: ToggleBookmark

Topic 3 already named this UseCase in passing: `ToggleBookmarkUseCase`. It fits the same shape as `LikePostUseCase` — one rule, two repositories — so it is the right second feature: nothing new to learn about the rule itself, only about wiring a second one.

The rule, in plain words: toggle a post's bookmark, then record the interaction. The sequence matters, exactly as in Topic 3 — the bookmark change first, the analytics record second — and the UseCase owns that sequence, not the ViewModel.

```kotlin
class ToggleBookmarkUseCase(
    private val postRepository: PostRepository,
    private val analyticsRepository: AnalyticsRepository
) {
    suspend operator fun invoke(postId: String) {
        postRepository.toggleBookmark(postId)
        analyticsRepository.recordInteraction(postId, "bookmark_toggled")
    }
}
```

The snippets below are teaching snippets, not a complete runnable Android project. They extend Topic 4's `DefaultAppContainer` and `RepositoryModule`; they do not replace them.

One decision to name before wiring anything: which ViewModel owns this rule? This draft uses a `PostDetailViewModel` — a second ViewModel, not the `FeedViewModel` from Topic 4. That is deliberate: a second ViewModel is what forces a second factory in manual DI, which is exactly the cost Topic 4 warned about in Section 5.

```kotlin
class PostDetailViewModel(
    private val toggleBookmark: ToggleBookmarkUseCase
) : ViewModel()
```

## 2. Manual DI: what you add

Manual DI makes the cost visible, because every new dependency is an edit in three places: the container, a factory, and the call site.

**Step 1 — the container.** Add one line, in dependency order. The repositories already exist, so the UseCase is built from them, just like `LikePostUseCase` was:

```kotlin
interface AppContainer {
    val postRepository: PostRepository
    val analyticsRepository: AnalyticsRepository
    val likePostUseCase: LikePostUseCase
    val toggleBookmarkUseCase: ToggleBookmarkUseCase
}

class DefaultAppContainer : AppContainer {
    override val postRepository: PostRepository =
        DefaultPostRepository(/* data sources */)
    override val analyticsRepository: AnalyticsRepository =
        DefaultAnalyticsRepository(/* data sources */)

    override val likePostUseCase: LikePostUseCase =
        LikePostUseCase(postRepository, analyticsRepository)
    override val toggleBookmarkUseCase: ToggleBookmarkUseCase =
        ToggleBookmarkUseCase(postRepository, analyticsRepository)
}
```

**Step 2 — a second factory.** One factory per ViewModel is the honest manual-DI shape from Topic 4, so a second ViewModel means a second factory — not a shared "god factory" with a `when` over every ViewModel:

```kotlin
class PostDetailViewModelFactory(
    private val toggleBookmark: ToggleBookmarkUseCase
) : ViewModelProvider.Factory {
    @Suppress("UNCHECKED_CAST")
    override fun <T : ViewModel> create(modelClass: Class<T>): T {
        if (modelClass.isAssignableFrom(PostDetailViewModel::class.java)) {
            return PostDetailViewModel(toggleBookmark) as T
        }
        throw IllegalArgumentException("Unknown ViewModel class")
    }
}
```

**Step 3 — the call site.** Same three lines as Topic 4, with the new factory:

```kotlin
class PostDetailActivity : ComponentActivity() {
    private val viewModel: PostDetailViewModel by viewModels {
        val container = (application as MyApplication).container
        PostDetailViewModelFactory(container.toggleBookmarkUseCase)
    }
}
```

Count what happened: one new UseCase, one new container entry, one new factory class, one new call site. Nothing in the first feature changed. That is manual DI working — and it is also the repetition that grows with every feature.

## 3. Hilt: what you add — and what you don't

Hilt is where the second feature pays off, because most of the graph already exists.

**What you add:** the UseCase, with an `@Inject` constructor, and the ViewModel, with `@HiltViewModel` — the same two annotations as Topic 4:

```kotlin
class ToggleBookmarkUseCase @Inject constructor(
    private val postRepository: PostRepository,
    private val analyticsRepository: AnalyticsRepository
) { /* same invoke() as Section 1 */ }

@HiltViewModel
class PostDetailViewModel @Inject constructor(
    private val toggleBookmark: ToggleBookmarkUseCase
) : ViewModel()
```

And the UI just asks for it, with no factory argument:

```kotlin
@Composable
fun PostDetailScreen(viewModel: PostDetailViewModel = hiltViewModel()) {
    // Render detail state, forward bookmark taps to viewModel.onBookmarkClicked(...)
}
```

**What you don't add:** a module entry for the repositories, a factory, or a container entry. Topic 4's `RepositoryModule` already provides `PostRepository` and `AnalyticsRepository`, and Hilt builds the `@Inject` UseCase from them automatically. The detail screen's Activity still needs `@AndroidEntryPoint` — that is per-screen, not per-feature, and forgetting it is still the most common Hilt mistake from Topic 4.

That asymmetry is the whole lesson: in manual DI, the second feature costs about as much wiring as the first; in Hilt, it costs roughly two annotated classes, because the graph is already there.

## 4. Side by side: first feature vs second feature

| Step | Manual DI, 2nd feature | Hilt, 2nd feature |
|---|---|---|
| UseCase | New class, same shape as `LikePostUseCase` | New class with `@Inject` constructor |
| Repositories | Already in the container, reused | Already in `RepositoryModule`, reused — no new module entry |
| Container / module | One new container entry | Nothing new |
| ViewModel creation | One new factory class + new call site | Generated factory from `@HiltViewModel`; UI calls `hiltViewModel()` |
| Entry point | Nothing new (Activity already wires its factory) | `@AndroidEntryPoint` on the detail Activity, if not already present |
| Total new plumbing | Container entry + factory + call site | Two annotations on new classes |

The rule of thumb from Topic 4 still applies, now with evidence: add Hilt when the manual version's repetition is the actual problem. After two features, you can point at the two near-identical factories and say exactly where the repetition lives.

## 5. Testing the second feature

Same principle as Topic 4, Section 10: construct the ViewModel directly with fakes, no framework in either world.

```kotlin
val viewModel = PostDetailViewModel(
    toggleBookmark = ToggleBookmarkUseCase(
        FakePostRepository(), FakeAnalyticsRepository()
    )
)
// Call onBookmarkClicked, assert the fakes recorded the toggle and the interaction.
```

What to assert, in order: the post's bookmark state flipped, and the interaction was recorded. If only one of those happened, the UseCase's sequence is broken — and because the rule lives in the UseCase, the fix is in one place, for every screen that bookmarks.

## 6. Common mistakes

| Mistake | What actually happens |
|---|---|
| Reusing `FeedViewModelFactory` for the detail ViewModel, or building a shared factory with a `when` over all ViewModels | The factory stops being one ViewModel's construction and becomes a god object — the first sign from Topic 4 that the graph has outgrown manual DI. |
| Adding a second `@Provides` for `PostRepository` in a new module | Hilt cannot choose between two unqualified bindings for one type; reuse Topic 4's module, don't duplicate it. |
| Putting bookmark logic in `PostDetailViewModel` instead of the UseCase | The rule is now tied to one screen; a second screen that bookmarks has to re-implement it, or call the detail ViewModel. |
| Forgetting `@AndroidEntryPoint` on the detail Activity | Injection never runs for that screen; the crash or missing dependency shows up at runtime, not compile time. |
| Using Hilt in the unit test | Slower setup, no benefit — construct the ViewModel directly with fakes, as in Section 5. |

## 7. Practice and knowledge check

### Exercise 1: Count the edits

Starting from Topic 4's finished graph, list every file or class you must touch to add `ToggleBookmarkUseCase` in (a) manual DI and (b) Hilt. Which list is longer, and which entries are genuinely new logic versus repeated plumbing?

<details>
<summary>Suggested answer</summary>

(a) The UseCase itself, one container entry, one factory class, one call site — four touches, three of them plumbing.
(b) The UseCase with `@Inject` and the ViewModel with `@HiltViewModel` — two touches, both on the new classes themselves. The repositories, module, and factory generation are all reused.

</details>

### Exercise 2: A third feature that should not be a UseCase

Topic 3, Section 6: a UseCase earns its place when a rule is reused or spans repositories. Name a detail-screen action that should go straight through `PostRepository` instead of a new UseCase, and say why.

<details>
<summary>Suggested answer</summary>

A plain read — for example, loading a post's current details for display — is a single repository call with no sequence, combination, or reuse. Wrapping it in a UseCase would only forward the call, adding a layer with no responsibility.

</details>

### Knowledge check

<details>
<summary>Why does the second feature cost less wiring in Hilt than the first?</summary>

Because the first feature already paid for the shared graph: the repository module, the application annotation, and the entry-point setup. The second feature only adds its own UseCase and ViewModel; Hilt generates the rest from what already exists.

</details>

<details>
<summary>When is a second manual-DI factory a warning sign, not just boilerplate?</summary>

When factories start looking identical except for one parameter, and the container's build order is the thing you have to think about before adding a feature. That repetition is what Topic 4 said a framework automates.

</details>

## 8. Interview answer and checkpoint

> Adding a second feature to an existing DI graph shows what each approach costs. With manual DI, the new UseCase means a new container entry, a new factory for its ViewModel, and a new call site — the same wiring as the first feature, repeated. With Hilt, the repositories are already provided by the existing module, so the new UseCase only needs an `@Inject` constructor and its ViewModel only needs `@HiltViewModel`; Hilt generates the factory and the UI calls `hiltViewModel()`. The architecture does not change — the UseCase still owns the rule, the ViewModel still only holds screen state — but the second feature is where you can see, concretely, why a framework pays off at scale and why manual DI is still the right way to learn the graph first.

Before continuing, make sure you can:

- [ ] Add a UseCase to Topic 4's manual container and write its ViewModel factory, without touching the first feature.
- [ ] Add the same UseCase in Hilt without duplicating the repository module.
- [ ] Explain why the second feature's Hilt cost is smaller than its manual-DI cost.
- [ ] Test the new ViewModel with fake repositories, without any DI framework.
- [ ] Decide, with reasons, whether a new action deserves a UseCase at all.

**Next learning step:** [State Management](../06-State-Management/notes.md) — give feed and detail screens explicit UI state, handle loading and failures, and keep bookmark data consistent across screens.

## 9. Official references

- [Guide to app architecture — UI layer and ViewModel](https://developer.android.com/topic/architecture) — responsibilities and boundaries.
- [Manual dependency injection](https://developer.android.com/training/dependency-injection/manual) — containers, factories, and scoping by hand.
- [Dependency injection with Hilt](https://developer.android.com/training/dependency-injection/hilt-android) — `@HiltAndroidApp`, `@AndroidEntryPoint`, `@HiltViewModel`, modules, and scopes.
- [ViewModel overview](https://developer.android.com/topic/libraries/architecture/viewmodel) — ViewModel creation and lifetime, from Topic 1.

[Back to the course roadmap](../../README.md)

# Phase 5 — Architecture: Modularization

> **Next step after Topic 7:** Move the feed and post detail flow out of a single `:app` module while keeping its repository, ViewModels, and navigation behavior intact.
>
> **Prerequisites:** [Repository Pattern](../02-Repository-Pattern/notes.md), [ViewModel and Hilt wiring](../04-UseCase-ViewModel-DI/notes.md), and [Navigation](../07-Navigation/notes.md).
>
> **Learning outcome:** Draw a Gradle dependency graph, choose which types a module exposes, and wire the same feed and detail screens through Hilt and Navigation Compose after moving them.

## Table of Contents

1. [Why split a module?](#1-why-split-a-module)
2. [Draw the dependency graph first](#2-draw-the-dependency-graph-first)
3. [Create the modules and declare dependencies](#3-create-the-modules-and-declare-dependencies)
4. [Keep repository wiring in the app](#4-keep-repository-wiring-in-the-app)
5. [Let the feature own its navigation graph](#5-let-the-feature-own-its-navigation-graph)
6. [Migrate in small steps](#6-migrate-in-small-steps)
7. [Common mistakes](#7-common-mistakes)
8. [Practice and knowledge check](#8-practice-and-knowledge-check)
9. [Official references](#9-official-references)

## 1. Why split a module?

In Topic 7, `FeedViewModel` asks a `PostRepository` for data, and the navigation graph opens detail with a post ID. Those are already useful boundaries. But if everything is in `:app`, a feed screen can still import a database DAO directly and Gradle will happily compile it.

| Boundary | What it gives you |
|---|---|
| Package | Groups related classes by name. Packages in the same Gradle module can still use each other's `internal` Kotlin declarations. |
| Architecture layer | Defines a responsibility and a dependency rule, such as the UI going through a repository to get data. You can use layers within one module. |
| Gradle module | Has its own build configuration, sources, and declared dependencies. A feature without a dependency on the data implementation cannot import it. |

Start with one module while the app is small and the boundaries are still changing. Extract a module when you can name what it owns and what callers actually need from it. Smaller inputs can let Gradle reuse more work when you edit a feature, but extra modules add build configuration and APIs to maintain. Measure build times before treating a split as a performance fix.

A Gradle module is also different from a Hilt `@Module`: the Gradle module controls what code compiles together; the Hilt module declares how objects are provided. The feature below is an ordinary Android library packaged with the app. Dynamic delivery is a separate choice.

## 2. Draw the dependency graph first

Keep feed and detail together: they are two destinations of the same posts feature. Separate the repository contract from its implementation so UI code can work with the contract alone.

| Gradle module | What it owns |
|---|---|
| `:app` | The application, host activity, top-level `NavHost`, and Hilt bindings that assemble the app |
| `:feature:posts` | Feed and detail screens, ViewModels and UI state, feature routes, and rules used only by this feature |
| `:core:posts` | The shared `Post` model and `PostRepository` interface from the earlier topics |
| `:data:posts` | `DefaultPostRepository`, its data sources, and mappings between storage or API types and `Post` |

```mermaid
flowchart LR
    app[":app"] --> feature[":feature:posts"]
    app --> data[":data:posts"]
    app --> contract[":core:posts"]
    feature --> contract
    data --> contract
```

An arrow points from a module to a dependency it declares. The feature and the data implementation both know the repository interface. Only the app knows both sides, so it can connect them. A ViewModel still calls `repository.loadPosts()` at runtime; Hilt supplies the concrete object the app selected. The UI does not need a dependency arrow to that object's implementation.

This is one layout for the practice app. It gives you a concrete constraint: adding a Room DAO later changes `:data:posts`. The feature still deals in `Post` and `PostRepository`.

## 3. Create the modules and declare dependencies

Use your working Topic 7 Android Studio app. These snippets show the files and settings you change in that app; the roadmap repo contains the lesson notes.

1. Add a Kotlin/JVM library for `:core:posts` and Android libraries (`com.android.library`) for `:feature:posts` and `:data:posts`. Use the project's existing Kotlin and Android Gradle Plugin setup. Give each Android library its own namespace and keep its SDK and JVM target settings compatible with the app.
2. Move the types listed in the table. For the snippets below, the packages are `com.example.posts.core`, `com.example.posts.feature`, `com.example.posts.data`, and `com.example.posts.app`. Use your own package names consistently. Leave `Post` and `PostRepository` public so other modules can use them.
3. Move the dependencies with the code. Enable Compose and reuse the Compose compiler, Navigation Compose, Kotlin serialization, lifecycle, and AndroidX Hilt Compose setup in `:feature:posts`. Keep Navigation Compose in `:app` for its host. Use the project's Hilt Gradle plugin, `hilt-android`, and compiler setup in the app and Android libraries that contain Hilt ViewModels, bindings, or `@Inject` constructors.

In the root `settings.gradle.kts`, keep the app and include the three new projects:

```kotlin
include(":app", ":core:posts", ":feature:posts", ":data:posts")
```

The path `:feature:posts` maps to `feature/posts/`, with its own `build.gradle.kts` and `src/`. Add these project dependencies to the existing `dependencies` blocks; keep the library dependencies used by each module.

```kotlin
// feature/posts/build.gradle.kts and data/posts/build.gradle.kts
dependencies {
    implementation(project(":core:posts"))
}
```

```kotlin
// app/build.gradle.kts
dependencies {
    implementation(project(":feature:posts"))
    implementation(project(":data:posts"))
    implementation(project(":core:posts")) // The app's Hilt binding uses PostRepository.
}
```

**`implementation` vs `api`:** Use `implementation` for dependencies that the module uses internally or that callers already declare themselves. It does not make that dependency available automatically on a consumer's compile classpath. Use `api` in a library when you intend consumers to compile against types from that dependency as part of the library's public contract. For example, if you kept Topic 6's `observePosts(): Flow<List<Post>>`, `Flow` is part of the contract. Apply the `java-library` plugin alongside the Kotlin/JVM plugin in `:core:posts` and declare the project's coroutines core dependency with `api`.

## 4. Keep repository wiring in the app

The ViewModels keep their existing `PostRepository` constructor parameter. Put the binding in `:app`, which can see both that interface and `DefaultPostRepository`. This assumes the implementation in `:data:posts` has an `@Inject` constructor and Hilt knows how to supply its dependencies. If you construct the repository yourself, keep Topic 4's `@Provides` form instead.

```kotlin
package com.example.posts.app

import com.example.posts.core.PostRepository
import com.example.posts.data.DefaultPostRepository
import dagger.Binds
import dagger.Module
import dagger.hilt.InstallIn
import dagger.hilt.components.SingletonComponent
import javax.inject.Singleton

@Module
@InstallIn(SingletonComponent::class)
abstract class PostBindings {
    @Binds
    @Singleton
    abstract fun bindPostRepository(implementation: DefaultPostRepository): PostRepository
}
```

Replace the old binding for `PostRepository` rather than adding a second one. Keep unrelated bindings in place. The app's `@HiltAndroidApp` application stays in `:app`, and the host activity stays an `@AndroidEntryPoint`. The app needs the Gradle dependencies that bring the relevant Hilt bindings and injected classes into its build. `@Singleton` gives these consumers one repository instance per application component; it does not make the data persist across process death.

## 5. Let the feature own its navigation graph

The app needs a way to register the posts feature and start it. Within the feature, a tap still navigates with a `String` ID and each back stack entry still owns its ViewModel. Move Topic 7's `FeedRoute`, `PostDetailRoute`, and ViewModels with the destinations into `:feature:posts`.

```kotlin
// In :feature:posts
package com.example.posts.feature

import androidx.hilt.lifecycle.viewmodel.compose.hiltViewModel
import androidx.navigation.NavGraphBuilder
import androidx.navigation.NavHostController
import androidx.navigation.compose.composable
import androidx.navigation.compose.navigation
import kotlinx.serialization.Serializable

@Serializable
object PostsGraph

@Serializable
internal object FeedDestination

@Serializable
internal data class PostDetailDestination(val postId: String)

fun NavGraphBuilder.postsGraph(navController: NavHostController) {
    navigation<PostsGraph>(startDestination = FeedDestination) {
        composable<FeedDestination> { entry ->
            FeedRoute(
                viewModel = hiltViewModel<FeedViewModel>(entry),
                onPostClick = { postId -> navController.navigate(PostDetailDestination(postId)) }
            )
        }

        composable<PostDetailDestination> { entry ->
            PostDetailRoute(
                viewModel = hiltViewModel<PostDetailViewModel>(entry),
                onBack = { navController.popBackStack() }
            )
        }
    }
}
```

```kotlin
// In :app
package com.example.posts.app

import androidx.compose.runtime.Composable
import androidx.navigation.NavHostController
import androidx.navigation.compose.NavHost
import androidx.navigation.compose.rememberNavController
import com.example.posts.feature.PostsGraph
import com.example.posts.feature.postsGraph

@Composable
fun PostsNavHost(navController: NavHostController = rememberNavController()) {
    NavHost(navController = navController, startDestination = PostsGraph) {
        postsGraph(navController)
    }
}
```

The app uses the public graph entry and registration function. It can enter the graph without knowing its internal route classes. `PostDetailViewModel` still uses `savedStateHandle.toRoute<PostDetailDestination>()` to read the ID. The controller stays in the graph; the screens still take callbacks. If you change the route classes' fully qualified names in an already shipped app, check what happens to an old saved back stack on upgrade.

**For the XML version:** Put `posts_graph.xml`, the Fragments, and their Safe Args setup in the posts library. Use `<include app:graph="@navigation/posts_graph" />` in the app's host graph. Keep feed-to-detail actions inside the library's graph so the app does not need to import its Fragments.

## 6. Migrate in small steps

1. **Capture the baseline.** Build the app and try feed → detail → Back before moving files.
2. **Extract the contract.** Move `Post` and `PostRepository`, update imports in the app, and build. Leave the implementation and screens in place for this step.
3. **Extract data.** Move the implementation and its dependencies. Wire it from the app and check that Hilt can still construct the graph.
4. **Extract the feature.** Move UI, ViewModels, and feature destinations. Install its graph from the app host and check the same user flow.

```bash
./gradlew :app:assembleDebug
./gradlew :feature:posts:dependencies --configuration debugCompileClasspath
```

For the debug variant, the feature's compile classpath should include `:core:posts` and exclude both `:data:posts` and `:app`. In Android Studio, run the app, open two posts in turn, and verify Back returns to the existing feed. Rotate while on detail and verify it still displays the chosen post. Build after each move so a missing plugin, import, or binding has a small set of possible causes.

## 7. Common mistakes

| Mistake | Better design |
|---|---|
| Splitting every screen into its own module | Group screens that change together; keep feed and detail in the posts feature. |
| Giving the feature a dependency on `:data:posts` to get a DAO | Keep storage behind `PostRepository` and bind the implementation in the app. |
| Exposing every dependency with `api` | Expose what the public contract needs; keep implementation dependencies local. |
| Moving unrelated code into `:core:common` | Share types when there is an actual caller and a clear owner. |
| Making two features depend on each other for navigation | Have the app coordinate the transition through a public feature entry; use a small shared contract for genuinely shared data. |
| Copying a class or Hilt binding to another module instead of moving it | Keep one owner. Remove the old declaration once callers use the new one. |

## 8. Practice and knowledge check

1. Draw the graph and explain each arrow before moving any files. Which arrows would change if the data implementation moved from an in-memory store to Room?
2. Apply the split to the Topic 7 app. Try importing `DefaultPostRepository` from a ViewModel in the feature without adding a dependency, then remove the failed import. Explain why Hilt can still give the ViewModel that implementation at runtime.
3. If you have Topic 2's fake repository, adapt it to your current `PostRepository` contract and select it at the app's binding. Run the same navigation flow with two seeded posts. The feature should not need any source changes.

<details>
<summary>Why does the app explicitly depend on the contract if both libraries already use it?</summary>

The app's binding mentions `PostRepository` in its signature, so the app needs that type at compile time. The libraries declare the contract with `implementation` and do not re-export it to the app.

</details>

<details>
<summary>Does extracting these modules change who owns the detail ViewModel?</summary>

No. It still belongs to that detail back stack entry because `hiltViewModel(entry)` uses the entry as owner. A Gradle module groups code for building; a navigation entry owns state for one visit at runtime.

</details>

> **Interview checkpoint:** I split code where a module can own a coherent responsibility. I decide who can depend on whom, keep public APIs small, and assemble concrete implementations in the app. I verify the split through the compile classpath and by checking that users can still complete the same flow.

**Next learning step:** Scalable App Structure, the next topic on the [roadmap](../../Roadmap.png). Plan how this pattern grows when the app has several features.

## 9. Official references

- [Guide to Android app modularization](https://developer.android.com/topic/modularization) — benefits, tradeoffs, and module boundaries.
- [Common modularization patterns](https://developer.android.com/topic/modularization/patterns) — feature modules, data modules, and dependency inversion.
- [Hilt in multi-module apps](https://developer.android.com/training/dependency-injection/hilt-multi-module) — regular Gradle modules and dynamic feature modules.
- [Nested navigation graphs](https://developer.android.com/guide/navigation/design/nested-graphs) — typed routes in Navigation Compose.
- [Navigate with feature modules](https://developer.android.com/guide/navigation/integrations/multi-module) — how an app includes a library's XML graph.
- [Gradle's Java Library plugin](https://docs.gradle.org/current/userguide/java_library_plugin.html) — compile classpath separation with `api` and `implementation`.

[Previous: Navigation (Compose and XML)](../07-Navigation/notes.md) · [Back to the course roadmap](../../README.md)

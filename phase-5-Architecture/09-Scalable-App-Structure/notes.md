# Phase 5 — Architecture: Scalable App Structure

> **Next step after Topic 8:** Add a Bookmarks screen to the modular posts app. Reuse the existing post detail screen and keep both features working from the same data.
>
> **Prerequisites:** [Modularization](../08-Modularization/notes.md), [State Management](../06-State-Management/notes.md), and [Navigation](../07-Navigation/notes.md).
>
> **Learning outcome:** Decide what belongs to each feature, connect two features through the app, and check that a storage change stays behind the repository.

## Table of Contents

1. [Start with the user flow](#1-start-with-the-user-flow)
2. [Add the feature to the project](#2-add-the-feature-to-the-project)
3. [Share post data through the repository](#3-share-post-data-through-the-repository)
4. [Connect the two features in the app](#4-connect-the-two-features-in-the-app)
5. [Decide when to extract shared code](#5-decide-when-to-extract-shared-code)
6. [Verify the boundaries and behavior](#6-verify-the-boundaries-and-behavior)
7. [Practice and knowledge check](#7-practice-and-knowledge-check)
8. [Official references](#8-official-references)

## 1. Start with the user flow

In Topic 8, `:feature:posts` owned the feed and post detail. Now a user wants to open **Bookmarks** from the feed, choose a saved post, remove its bookmark on detail, and press Back. The Bookmarks list should reflect that change.

Decide who owns each part before adding files:

| Responsibility | Owner |
|---|---|
| Render the saved list, including empty and error states | `:feature:bookmarks` |
| Show a post by ID and handle its bookmark button | `:feature:posts` |
| Define what a `Post` is and how callers read or update posts | `:core:posts` |
| Store and publish the current bookmark status | `:data:posts`, through the repository |
| Connect the feed, Bookmarks, and detail destinations | `:app` for transitions between features |

The two lists serve different purposes, so they can have separate UI state. The bookmark flag itself is shared application data. Keeping a second mutable list of saved posts in the Bookmarks ViewModel would give you two places to update when a user unbookmarks a post.

## 2. Add the feature to the project

Use the practice app from Topic 8. Add an Android library for the new screen and keep feature-specific files together:

```text
app/                   # Activity, top-level NavHost, Hilt bindings
feature/
├── posts/             # Feed, detail, and the posts navigation graph
└── bookmarks/         # Destination, screen, UI state, and ViewModel
core/
└── posts/             # Post and PostRepository
data/
└── posts/             # DefaultPostRepository and its storage
```

Keep the project dependencies from Topic 8. Add the following lines to the indicated files:

```kotlin
// settings.gradle.kts
include(":feature:bookmarks")
```

```kotlin
// feature/bookmarks/build.gradle.kts, inside dependencies { ... }
implementation(project(":core:posts"))

// app/build.gradle.kts, inside dependencies { ... }
implementation(project(":feature:bookmarks"))
```

Reuse the Compose, Lifecycle, Navigation Compose, Kotlin serialization, and Hilt setup from the posts library. For these examples, the new package is `com.example.posts.bookmarks`. Use a distinct Android namespace for this library.

The app can see both features. Each feature depends on `:core:posts`; neither needs a project dependency on the other or on `:data:posts`. Keep Topic 8's Hilt binding for `PostRepository`. Adding another consumer of the interface does not require another binding.

## 3. Share post data through the repository

If you used Topic 7's one-shot reads, add the observable `PostRepository.observePosts(): Flow<List<Post>>` contract from [Topic 6](../06-State-Management/notes.md#9-when-repository-data-is-a-stream). Keep `toggleBookmark(postId)` from Topic 5. If your `Post` model doesn't yet have the flag, add `val isBookmarked: Boolean = false` to it. When the public repository interface exposes `Flow`, export the coroutines core dependency with `api` from the contract module as in Topic 8.

In this small exercise, `observePosts()` emits the full collection, including saved posts. In an in-memory implementation, it can expose a read-only `StateFlow` from the same store that `toggleBookmark()` updates. Update the affected post by ID and publish a new list. If your feed later loads one page at a time, give the repository a dedicated bookmarked-posts query so the screen can find saved posts outside the loaded pages.

The Bookmarks ViewModel derives the list from that stream. It owns whether its screen is loading, ready, or failed; it doesn't own a second copy of the bookmark data that it can write to.

```kotlin
package com.example.posts.bookmarks

import androidx.lifecycle.ViewModel
import androidx.lifecycle.viewModelScope
import com.example.posts.core.Post
import com.example.posts.core.PostRepository
import dagger.hilt.android.lifecycle.HiltViewModel
import javax.inject.Inject
import kotlinx.coroutines.CancellationException
import kotlinx.coroutines.flow.SharingStarted
import kotlinx.coroutines.flow.StateFlow
import kotlinx.coroutines.flow.catch
import kotlinx.coroutines.flow.map
import kotlinx.coroutines.flow.stateIn

internal sealed interface BookmarksUiState {
    object Loading : BookmarksUiState
    data class Content(val posts: List<Post>) : BookmarksUiState
    object Failed : BookmarksUiState
}

@HiltViewModel
internal class BookmarksViewModel @Inject constructor(
    repository: PostRepository
) : ViewModel() {
    val uiState: StateFlow<BookmarksUiState> = repository.observePosts()
        .map<List<Post>, BookmarksUiState> { posts ->
            BookmarksUiState.Content(posts.filter { it.isBookmarked })
        }
        .catch { error ->
            if (error is CancellationException) throw error
            emit(BookmarksUiState.Failed)
        }
        .stateIn(
            scope = viewModelScope,
            started = SharingStarted.WhileSubscribed(5_000),
            initialValue = BookmarksUiState.Loading
        )
}
```

For the screen, use an `internal` composable named `BookmarksScreen` with `state: BookmarksUiState` and `onPostClick: (String) -> Unit`. Render an empty message for `Content(emptyList())` and a separate message for `Failed`. For each row, send `post.id` through the callback. Keep row selection independent of data loading.

## 4. Connect the two features in the app

Give the app a small way to open a post detail. Add this function in the same package as Topic 8's posts navigation graph. The route type stays `internal` to the posts feature.

```kotlin
package com.example.posts.feature

import androidx.navigation.NavController

fun NavController.openPostDetail(postId: String) {
    navigate(PostDetailDestination(postId))
}
```

In Topic 8's `postsGraph`, add an `onOpenBookmarks: () -> Unit` parameter alongside `navController`. Pass it to `FeedRoute`, then to `FeedScreen`, and add a Bookmarks button that calls it. Place the button where it remains available when the feed list is empty. The feed reports a click; it does not know which route the app uses for Bookmarks.

The Bookmarks library exposes its own entry destination and a function to register it. It collects the ViewModel state at the destination, leaving the screen free of controllers and ViewModels.

```kotlin
package com.example.posts.bookmarks

import androidx.compose.runtime.getValue
import androidx.hilt.lifecycle.viewmodel.compose.hiltViewModel
import androidx.lifecycle.compose.collectAsStateWithLifecycle
import androidx.navigation.NavGraphBuilder
import androidx.navigation.compose.composable
import kotlinx.serialization.Serializable

@Serializable
object BookmarksDestination

fun NavGraphBuilder.bookmarksDestination(onPostClick: (String) -> Unit) {
    composable<BookmarksDestination> { entry ->
        val viewModel = hiltViewModel<BookmarksViewModel>(entry)
        val state by viewModel.uiState.collectAsStateWithLifecycle()
        BookmarksScreen(state = state, onPostClick = onPostClick)
    }
}
```

Update the existing host in `:app`. It wires the feed's Bookmarks action to the new destination and the saved row's click to the existing detail destination.

```kotlin
package com.example.posts.app

import androidx.compose.runtime.Composable
import androidx.navigation.NavHostController
import androidx.navigation.compose.NavHost
import androidx.navigation.compose.rememberNavController
import com.example.posts.bookmarks.BookmarksDestination
import com.example.posts.bookmarks.bookmarksDestination
import com.example.posts.feature.PostsGraph
import com.example.posts.feature.openPostDetail
import com.example.posts.feature.postsGraph

@Composable
fun PostsNavHost(navController: NavHostController = rememberNavController()) {
    NavHost(navController = navController, startDestination = PostsGraph) {
        postsGraph(
            navController = navController,
            onOpenBookmarks = { navController.navigate(BookmarksDestination) }
        )
        bookmarksDestination(
            onPostClick = { id -> navController.openPostDetail(id) }
        )
    }
}
```

Navigation Compose can navigate directly to a registered route inside a nested graph. Here the posts feature owns the typed route, and `:app` calls its entry function with just the ID. The detail ViewModel still reads the ID from its own `SavedStateHandle`. Back pops the detail visit and reveals the Bookmarks entry; there is no need to navigate to Bookmarks again.

## 5. Decide when to extract shared code

Ask what changes together and who will maintain the shared API. A standalone module is useful when it gives callers a stable thing to depend on.

| When you see this | Start here |
|---|---|
| A component is used only by Bookmarks | Keep it local to the feature, even if another feature might use it later. |
| Several features need the same theme, typography, or app-wide UI components | Put those stable pieces in a design system library. Keep screen-specific UI and navigation in the features. |
| Two features implement the same business rule | Give the rule one owner. Extract a use case when it is reused or needs to coordinate multiple repositories; a simple screen-specific filter can stay local. |
| Several tests need the same fake repository | Share the fake through a test dependency. Keep test fixtures out of the production graph. |
| Several modules repeat the same Android build setup | Use a version catalog for dependency coordinates and versions. Extract repeated plugin configuration and defaults into a Gradle convention plugin when there is enough repetition to justify it. |

Avoid a catch-all `:core:common` module. When a shared module contains unrelated UI, analytics, and storage types, unrelated features end up depending on changes they don't need. Give each shared module a clear name and set of callers.

## 6. Verify the boundaries and behavior

Build your practice app and inspect the new feature's debug compile dependencies:

```bash
./gradlew :app:assembleDebug
./gradlew :feature:bookmarks:dependencies --configuration debugCompileClasspath
```

The dependency report should list `:core:posts` but no project dependency on `:app`, `:data:posts`, or `:feature:posts`.

| Check | Expected behavior |
|---|---|
| Seed two bookmarked posts and one unbookmarked post | Bookmarks shows only the two saved posts. |
| Open the second saved post | The existing detail screen shows that post. Back returns to Bookmarks. |
| Remove that bookmark from detail, then press Back | The removed post disappears once the list reflects the repository update. Press Back again to return to the feed. |
| Remove the last bookmark and reopen the list | The empty state is visible. |
| Test with a repository whose observation fails | The screen shows a load error instead of an empty list. |

For the unbookmark check, connect the detail button to Topic 5's bookmark action and confirm the repository write succeeds. The list derives the result from the shared repository. If the feed also shows bookmark flags, have it observe the same source as in Topic 6 so it can update too. In a UI navigation test, assert what appears after each tap and Back press rather than relying on how many invisible graph entries the controller keeps.

## 7. Practice and knowledge check

1. Annotate the dependency graph from Topic 8 with the two new arrows. Explain why each is needed.
2. Add a Search screen on paper. It can show a result from the posts repository and open detail. Name the callbacks and modules you would change. Which parts of Bookmarks would stay local?
3. Plan the Phase 6 migration from the in-memory store to Room. Identify the data module changes and the repository behavior that both features expect to keep.

<details>
<summary>Why can't Bookmarks just import the detail route or reuse its ViewModel?</summary>

The Bookmarks feature needs to tell the app which post the user picked. The app opens detail through the posts feature's public entry function. The detail ViewModel belongs to the new destination visit, and shared bookmark updates come from the repository.

</details>

<details>
<summary>What should change when Room replaces the in-memory store?</summary>

The data module gains the database, DAO, and mapping to the app's `Post` model. Its repository reads and writes the new store. As long as `PostRepository` keeps the same behavior, the feature modules need no changes for the storage swap.

</details>

> **Interview checkpoint:** To add a feature, first decide who owns the screen, the data, and the transitions. Give features small public entry points. Let the app coordinate navigation between them, and use the repository when several screens need to react to the same data.

**Next learning step:** Phase 6 starts with **Room Database** on the [roadmap](../../Roadmap.png). Use Room to give the repository durable storage while keeping the same contract for the features.

## 8. Official references

- [Recommendations for Android architecture](https://developer.android.com/topic/architecture/recommendations) — state ownership and repository boundaries.
- [Common modularization patterns](https://developer.android.com/topic/modularization/patterns) — organizing feature and data modules.
- [Nested navigation graphs](https://developer.android.com/guide/navigation/design/nested-graphs) — navigating to destinations in a nested graph.
- [Test navigation with Compose](https://developer.android.com/guide/navigation/testing/compose) — asserting destinations and visible content.
- [Sharing build logic in Gradle](https://docs.gradle.org/current/userguide/sharing_build_logic_between_subprojects.html) — convention plugins for repeated configuration.
- [Now in Android: Architecture Learning Journey](https://github.com/android/nowinandroid/blob/main/docs/ArchitectureLearningJourney.md) — a larger sample app with feature boundaries.

[Previous: Modularization](../08-Modularization/notes.md) · [Back to the course roadmap](../../README.md)

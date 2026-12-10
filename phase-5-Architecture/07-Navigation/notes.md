# Phase 5 — Architecture: Navigation (Compose and XML)

> **Next step after Topic 6:** Connect the feed and post detail screens without moving navigation decisions into the repository or ViewModel.
>
> **Prerequisites:** [State Management](../06-State-Management/notes.md), [ViewModel and Hilt wiring](../04-UseCase-ViewModel-DI/notes.md), and basic Compose or Fragment usage.
>
> **Learning outcome:** Navigate with a post ID, explain what Back does to the stack, rebuild a detail screen from its argument, and choose a ViewModel owner in Compose or a Fragment-based app.

## Table of Contents

1. [Think in destinations and back stack entries](#1-think-in-destinations-and-back-stack-entries)
2. [Navigation Compose: from feed to detail](#2-navigation-compose-from-feed-to-detail)
3. [Rebuild detail state from a post ID](#3-rebuild-detail-state-from-a-post-id)
4. [XML navigation: the same flow with Fragments](#4-xml-navigation-the-same-flow-with-fragments)
5. [Choose a ViewModel owner](#5-choose-a-viewmodel-owner)
6. [Common mistakes](#6-common-mistakes)
7. [Practice and knowledge check](#7-practice-and-knowledge-check)
8. [Official references](#8-official-references)

## 1. Think in destinations and back stack entries

Topic 6 gave the feed a ViewModel that loads posts and exposes `FeedUiState`. Now the user taps a post. The app needs to show that post's detail, keep the feed available for Back, and know which post to load if Android later restores the detail destination.

| Term | What it means in this example |
|---|---|
| Destination | A screen the app can visit: feed or post detail |
| Graph | The destinations, their arguments, and the starting destination |
| Host | The container that displays the current destination |
| Controller | The UI component that navigates and manages the back stack |
| Back stack entry | One visit to a destination, with its own arguments and lifetime |

Read the stack from bottom to top:

| Action | Stack | Visible screen |
|---|---|---|
| Open the app | `[Feed]` | Feed |
| Tap post A | `[Feed, Detail(A)]` | Post A |
| Press Back | `[Feed]` | The existing feed entry |
| Tap post B | `[Feed, Detail(B)]` | Post B |

`Detail(A)` and `Detail(B)` use the same destination definition. The post ID belongs to the particular entry. Calling `navigate(Feed)` from detail would add a new feed entry; popping returns to the one already on the stack.

System Back follows navigation history. An app-bar Up button follows the app's hierarchy. They both return to the feed in this simple flow; they can differ when a user enters detail from a deep link.

## 2. Navigation Compose: from feed to detail

This example uses Navigation Compose (`androidx.navigation:navigation-compose`, 2.8 or newer for typed routes) and the Kotlin serialization compiler plugin (`org.jetbrains.kotlin.plugin.serialization`, matching the app's Kotlin version). It builds on Topic 4's Hilt setup and uses `androidx.hilt:hilt-lifecycle-viewmodel-compose` (AndroidX Hilt 1.3 or newer) for the `hiltViewModel` import below. For a new Compose-only app, also evaluate [Navigation 3](https://developer.android.com/guide/navigation/navigation-3), which uses a different back stack API.

Declare a route for each destination. The detail route takes the same `String` ID used by the repository:

```kotlin
import androidx.compose.runtime.Composable
import androidx.hilt.lifecycle.viewmodel.compose.hiltViewModel
import androidx.navigation.NavHostController
import androidx.navigation.compose.NavHost
import androidx.navigation.compose.composable
import androidx.navigation.compose.rememberNavController
import kotlinx.serialization.Serializable

@Serializable
object FeedDestination

@Serializable
data class PostDetailDestination(val postId: String)

@Composable
fun PostsNavHost(navController: NavHostController = rememberNavController()) {
    NavHost(navController = navController, startDestination = FeedDestination) {
        composable<FeedDestination> { entry ->
            FeedRoute(
                viewModel = hiltViewModel<FeedViewModel>(entry),
                onPostClick = { postId ->
                    navController.navigate(PostDetailDestination(postId))
                }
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

Call `PostsNavHost()` from the Hilt-enabled activity's Compose content. Add `onPostClick: (String) -> Unit` to Topic 6's `FeedScreen` and forward the callback from `FeedRoute`:

```kotlin
import androidx.compose.runtime.Composable
import androidx.compose.runtime.getValue
import androidx.lifecycle.compose.collectAsStateWithLifecycle

@Composable
fun FeedRoute(viewModel: FeedViewModel, onPostClick: (String) -> Unit) {
    val state by viewModel.uiState.collectAsStateWithLifecycle()
    FeedScreen(state = state, onRefresh = viewModel::refresh, onPostClick = onPostClick)
}
```

In `FeedScreen`, replace the caption-only row inside `items(state.posts, key = { it.id })` with a clickable row (using the Material 3 `Button` already imported in Topic 6):

```kotlin
Button(onClick = { onPostClick(post.id) }) {
    Text(post.caption)
}
```

The click travels through the screen callback to the graph. This lets you preview or test the screen without building a `NavController`. An action that needs application logic, such as saving a post, still goes through a ViewModel and its dependencies. If a successful save should advance a flow, let the ViewModel expose the outcome and let the UI decide how to navigate without repeating the transition when that state is read again.

## 3. Rebuild detail state from a post ID

Pass `postId` as the argument. The detail ViewModel decodes the route from `SavedStateHandle` and loads the current post from `PostRepository`. That works even when there is no existing feed ViewModel, such as when Android restores the task after killing the process.

For the course's small, unpaginated sample, use Topic 6's `loadPosts()` and select one post. In an app with a paginated feed, add a repository lookup or stream by ID: a post missing from the current page may still exist.

```kotlin
import androidx.lifecycle.SavedStateHandle
import androidx.lifecycle.ViewModel
import androidx.lifecycle.viewModelScope
import androidx.navigation.toRoute
import dagger.hilt.android.lifecycle.HiltViewModel
import javax.inject.Inject
import kotlinx.coroutines.CancellationException
import kotlinx.coroutines.flow.MutableStateFlow
import kotlinx.coroutines.flow.asStateFlow
import kotlinx.coroutines.launch

sealed interface PostDetailUiState {
    object Loading : PostDetailUiState
    data class Content(val post: Post) : PostDetailUiState
    object Missing : PostDetailUiState
    object Failed : PostDetailUiState
}

@HiltViewModel
class PostDetailViewModel @Inject constructor(
    savedStateHandle: SavedStateHandle,
    private val postRepository: PostRepository
) : ViewModel() {
    private val postId = savedStateHandle.toRoute<PostDetailDestination>().postId

    private val _uiState = MutableStateFlow<PostDetailUiState>(PostDetailUiState.Loading)
    val uiState = _uiState.asStateFlow()

    init {
        viewModelScope.launch {
            _uiState.value = try {
                val post = postRepository.loadPosts().firstOrNull { it.id == postId }
                if (post != null) PostDetailUiState.Content(post) else PostDetailUiState.Missing
            } catch (cancelled: CancellationException) {
                throw cancelled
            } catch (error: Exception) {
                PostDetailUiState.Failed
            }
        }
    }
}
```

The UI collects the state with lifecycle awareness, as in Topic 6:

```kotlin
import androidx.compose.foundation.layout.Column
import androidx.compose.material3.Button
import androidx.compose.material3.CircularProgressIndicator
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.runtime.getValue
import androidx.lifecycle.compose.collectAsStateWithLifecycle

@Composable
fun PostDetailRoute(viewModel: PostDetailViewModel, onBack: () -> Unit) {
    val state by viewModel.uiState.collectAsStateWithLifecycle()
    PostDetailScreen(state = state, onBack = onBack)
}

@Composable
fun PostDetailScreen(state: PostDetailUiState, onBack: () -> Unit) {
    Column {
        Button(onClick = onBack) { Text("Back") }
        when (state) {
            PostDetailUiState.Loading -> CircularProgressIndicator()
            is PostDetailUiState.Content -> Text(state.post.caption)
            PostDetailUiState.Missing -> Text("This post is no longer available.")
            PostDetailUiState.Failed -> Text("Could not load this post.")
        }
    }
}
```

Typed routes catch mistakes such as passing the wrong argument type in code. They cannot guarantee the post exists or that the current user can see it. Keep unavailable or inaccessible content in the normal data and UI handling path. An ID is also smaller and less likely to become stale than a `Post` snapshot saved in navigation state. If bookmarks need to update live in both screens, have each ViewModel observe the shared repository data from Topic 6.

## 4. XML navigation: the same flow with Fragments

Use this alternative in an app that already uses Fragments. Add `androidx.navigation:navigation-fragment` and apply the Safe Args Kotlin plugin (`androidx.navigation.safeargs.kotlin`) with the matching Navigation version. Place this graph in `res/navigation/posts_graph.xml`. In the activity layout, host it in a `FragmentContainerView` with `android:name="androidx.navigation.fragment.NavHostFragment"`, `app:navGraph="@navigation/posts_graph"`, and `app:defaultNavHost="true"`.

```xml
<?xml version="1.0" encoding="utf-8"?>
<navigation xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:id="@+id/posts_graph"
    app:startDestination="@id/feedFragment">

    <fragment
        android:id="@+id/feedFragment"
        android:name="com.example.posts.FeedFragment">
        <action
            android:id="@+id/action_feedFragment_to_postDetailFragment"
            app:destination="@id/postDetailFragment" />
    </fragment>

    <fragment
        android:id="@+id/postDetailFragment"
        android:name="com.example.posts.PostDetailFragment">
        <argument
            android:name="postId"
            app:argType="string" />
    </fragment>
</navigation>
```

Use the actual package names for your fragments. Build the module to generate `FeedFragmentDirections` and `PostDetailFragmentArgs`. In `FeedFragment`, call the generated action from the adapter's row click callback (import `androidx.navigation.fragment.findNavController`):

```kotlin
private fun openPost(postId: String) {
    val direction = FeedFragmentDirections.actionFeedFragmentToPostDetailFragment(postId)
    findNavController().navigate(direction)
}
```

If the Fragment needs to read the ID directly, use `private val args: PostDetailFragmentArgs by navArgs()` with `androidx.navigation.fragment.navArgs`, then read `args.postId`. In the XML version of the app, the detail ViewModel can instead read the same named argument from its own `SavedStateHandle`:

```kotlin
private val postId = checkNotNull(savedStateHandle.get<String>("postId"))
```

That line replaces the typed `toRoute()` call in the Compose version of `PostDetailViewModel`; Section 3's loading logic stays the same. In the Hilt-enabled detail Fragment, obtain it with `private val viewModel: PostDetailViewModel by viewModels()` (import `androidx.fragment.app.viewModels`). Collect its UI state with `viewLifecycleOwner` so updates stop when the Fragment's view is destroyed.

| Responsibility | Navigation Compose | XML navigation |
|---|---|---|
| Define the route | Serializable Kotlin route in a `NavHost` | XML destination, arguments, and action |
| Open detail | `navigate(PostDetailDestination(id))` | `navigate(FeedFragmentDirections.actionFeedFragmentToPostDetailFragment(id))` |
| Read the ID in the ViewModel | `savedStateHandle.toRoute<PostDetailDestination>().postId` | `savedStateHandle.get<String>("postId")` |
| Return to feed | System Back or `popBackStack()` | System Back or `popBackStack()` |

## 5. Choose a ViewModel owner

Scope a ViewModel to the smallest owner that covers all the screens that need its state:

| State | Owner | Lifetime |
|---|---|---|
| Feed loading and refresh state | Feed destination entry, or the feed Fragment | Survives opening detail and returning to the same feed; clears when its owner is removed |
| Loading and error state for one post | Detail destination entry, or the detail Fragment | Each visit can own its own state; clears when that visit is removed normally |
| An unsaved draft across several editing screens | Parent navigation graph | Keeps the draft while moving between child destinations; clears when the graph is popped normally |
| A confirmed bookmark | Repository and backing storage | Shared by screens independently of the navigation stack |

For a Compose flow that really needs shared transient state, define a nested graph and pass its parent back stack entry as the `hiltViewModel` owner in its child destinations. In a Fragment graph, use `navGraphViewModels(R.id.edit_graph)` for a regular ViewModel, or `hiltNavGraphViewModels(R.id.edit_graph)` from `androidx.hilt:hilt-navigation-fragment` for a Hilt ViewModel. The parent graph must be on the stack when you request it.

On the normal Back path in this example, the detail entry is popped and its ViewModel is cleared; the feed entry remains. Across process death, the original ViewModels are gone. If Android restores the task, it can restore the navigation arguments and eligible saved state so new ViewModels can load their data again. Use durable storage for a draft that must survive leaving the flow or otherwise losing the task.

## 6. Common mistakes

| Mistake | Better design |
|---|---|
| Calling `navigate(Feed)` to go back | Pop the detail entry to reveal the existing feed |
| Calling `navigate()` directly in a composable body | Navigate from a user callback or handle a state-driven transition once in the UI |
| Passing a `NavController` through every row or into the ViewModel | Keep controller calls at the navigation boundary and pass callbacks to screens |
| Passing a full `Post` or relying on a feed ViewModel for detail | Pass an ID and read current data from the repository |
| Scoping both screens to the activity so bookmarks stay in sync | Give each screen its own ViewModel and observe the same repository |
| Using `popUpTo` on every forward action | Use it when earlier destinations should leave history, such as removing sign-in after a successful login |

## 7. Practice and knowledge check

1. Open post A from the feed, press Back, then open post B. Verify the visible captions and that Back returns to the existing feed without pushing a duplicate.
2. Use a fake repository to launch detail with an ID that is missing, then with a fake that throws. Check that the screen distinguishes missing content from failure to load.
3. Open a post and rotate the device. Verify that the same post is still visible. For a separate process restoration check, put the app in the background so it can save state, run `adb shell am kill <your.package>`, and reopen the same task from Recents. If Android restores the task, verify that detail loads the correct ID in a new ViewModel. Rotation alone doesn't test process death.
4. In a Compose UI test, supply a `TestNavHostController` with a `ComposeNavigator` to `PostsNavHost` in a Hilt test app with a fake repository. Tap a feed row and assert the detail content. Press Back and assert that the feed is visible again. Test `FeedScreen` on its own by passing a callback and checking that the tapped ID is the one it emits.

<details>
<summary>Should feed and detail share a ViewModel so a bookmark stays consistent?</summary>

No. The bookmark is application data. Give both ViewModels access to the same repository updates. Share a graph ViewModel when the screens belong to a flow with shared transient state, such as a draft.

</details>

<details>
<summary>Why can the app restore the correct post without restoring the old ViewModel?</summary>

The entry carries a small input: the post ID. When Android restores that entry, a new ViewModel reads the input and loads the latest available post. The repository still decides where the data comes from.

</details>

> **Interview checkpoint:** A destination defines a screen; an entry represents one visit with its own arguments and lifecycle. I keep the navigation controller at the UI boundary, pass small typed arguments, and use a destination ViewModel for screen state. When a flow needs shared temporary state, I scope it to the parent graph. Application data stays in the repository.

## 8. Official references

- [Design your navigation graph](https://developer.android.com/guide/navigation/design) — Compose and XML graph definitions.
- [Navigate to a destination](https://developer.android.com/guide/navigation/use-graph/navigate) — typed routes and callbacks at the UI boundary.
- [Type safety in Navigation](https://developer.android.com/guide/navigation/design/type-safety) — serializable routes and `toRoute()`.
- [Navigation and the back stack](https://developer.android.com/guide/navigation/backstack) — pushing, popping, and removing destinations with `popUpTo`.
- [Pass data between destinations](https://developer.android.com/guide/navigation/use-graph/pass-data) — XML arguments and Safe Args.
- [ViewModel scoping APIs](https://developer.android.com/topic/libraries/architecture/viewmodel/viewmodel-apis) — scope to destinations or graphs.
- [Test navigation in Compose](https://developer.android.com/guide/navigation/testing/compose) — test clicks, destination changes, and Back with a test controller.
- [AndroidX Hilt release notes](https://developer.android.com/jetpack/androidx/releases/hilt) — the Compose ViewModel artifact and import.

[Previous: State Management](../06-State-Management/notes.md) · [Next: Modularization](../08-Modularization/notes.md) · [Back to the course roadmap](../../README.md)

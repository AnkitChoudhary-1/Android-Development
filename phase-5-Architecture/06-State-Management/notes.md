# Phase 5 — Architecture: State Management

> **Next step after Topic 5:** State Management, the next item after Dependency Injection in the course's [roadmap](../../Roadmap.png).
>
> **Prerequisites:** [Compose state and state hoisting](../../phase-3-jetpack-compose/03-State-Management/notes.md), [Why MVVM Exists](../01-Why-MVVM-Exists/notes.md), [Repository Pattern](../02-Repository-Pattern/notes.md), and Topics 3–5 on UseCases and DI.
>
> **Learning outcome:** Design an explicit screen state, give each value a clear owner, produce state in a ViewModel, collect it safely in Compose, and explain how refreshes, bookmark changes, and restoration affect that state.

## Table of Contents

1. [From Compose values to an architecture problem](#1-from-compose-values-to-an-architecture-problem)
2. [Choose the owner before choosing the API](#2-choose-the-owner-before-choosing-the-api)
3. [Unidirectional data flow](#3-unidirectional-data-flow)
4. [Designing a screen state contract](#4-designing-a-screen-state-contract)
5. [Producing state in a ViewModel](#5-producing-state-in-a-viewmodel)
6. [Connecting the state to Compose](#6-connecting-the-state-to-compose)
7. [What StateFlow guarantees](#7-what-stateflow-guarantees)
8. [Applying this to the bookmark feature](#8-applying-this-to-the-bookmark-feature)
9. [When repository data is a stream](#9-when-repository-data-is-a-stream)
10. [Lifecycle and restoring small inputs](#10-lifecycle-and-restoring-small-inputs)
11. [Common mistakes](#11-common-mistakes)
12. [Practice and knowledge check](#12-practice-and-knowledge-check)
13. [Interview answer and checkpoint](#13-interview-answer-and-checkpoint)
14. [Official references](#14-official-references)

---

## 1. From Compose values to an architecture problem

Phase 3 answered a local question: how does Compose notice that a value changed? You used `mutableStateOf`, `remember`, and state hoisting to make a counter or text field work.

After Topics 1–5, the question is larger. A feed can load posts, refresh, fail while old posts remain visible, and receive a bookmark change from another screen. The ViewModel has its dependencies, but DI does not decide what the UI should show during those operations.

Imagine this sequence:

1. The feed displays ten posts.
2. The user refreshes.
3. The request fails.
4. The user rotates the phone.

Should the ten posts disappear? Should the error disappear? Should rotation start another request? Those are state ownership and transition decisions. Writing more `remember` calls does not make the decisions for you.

The goal is to describe the screen at any moment with data that the UI can render. Start with the behavior, then choose the state holder and observable API.

## 2. Choose the owner before choosing the API

Ask two questions about a value: **who needs it, and how long must it live?**

| Value | Typical owner | Why |
|---|---|---|
| Heart animation progress | Composable or a UI state holder | Controls a visual effect |
| Expanded caption | Local Compose state; saveable when restoration matters | Presentation behavior for one element |
| Feed posts, loading, and refresh error | Screen ViewModel | Describes a screen operation |
| Search query used to select data | Screen state holder, with saved-state support when needed | Changes the screen's data |
| A post's bookmark status | Repository and its backing storage/server | Shared application data |
| Whether a bookmark request is pending on this screen | Screen ViewModel | Describes an operation in progress |

The feed and detail ViewModels can each expose a post's bookmark status, but both obtain it from the repository. Their UI state is a representation of shared data; it is not a second independent authority for that data.

State hoisting still applies inside a screen. A value shared by two composables belongs at their lowest common owner. Move it into a ViewModel when it participates in screen logic or needs that owner's lifetime, rather than moving every widget flag there.

## 3. Unidirectional data flow

Unidirectional data flow, or UDF, gives updates a predictable path:

- State flows from a state holder to the UI.
- User actions flow from the UI to the component that handles them.
- Handling an action produces new state.

```mermaid
flowchart LR
    UI["Compose UI"] -->|Refresh or bookmark tap| VM["ViewModel"]
    VM -->|Read posts| Repo["PostRepository"]
    VM -->|Bookmark rule| UC["ToggleBookmarkUseCase"]
    UC -->|Change bookmark| Repo
    UC -->|Record interaction| Analytics["AnalyticsRepository"]
    Repo -->|Posts or data updates| VM
    VM -->|FeedUiState| UI
```

The ViewModel coordinates the screen. Topic 5's UseCase still owns the bookmark-and-analytics sequence. Topic 2's repository still owns access to posts.

A plain feed read can go directly through `PostRepository`, as Topic 3 explained. A new `LoadPostsUseCase` that only forwards a call would not add a responsibility to this example.

This pattern also leaves room for UI behavior. Opening a local dropdown or navigating after a direct UI tap can be handled by the UI. An action that needs application rules goes through the screen's action handler.

## 4. Designing a screen state contract

Use an explicit type to describe what the feed needs to render:

```kotlin
data class FeedUiState(
    val posts: List<Post> = emptyList(),
    val isLoading: Boolean = false,
    val hasLoaded: Boolean = false,
    val errorMessage: String? = null
)
```

Here, `isLoading` covers both the first load and a refresh. The UI can choose a larger initial indicator or a smaller refresh indicator by checking whether posts are already available.

`hasLoaded` means a load has succeeded at least once in this ViewModel. It distinguishes an initial empty list from a successfully loaded, empty feed. A failed first request leaves it false.

The screen's important combinations are:

| Situation | Posts | Loading | Has loaded | Error |
|---|---|---|---|---|
| First request running | Empty | True | False | None |
| First request failed | Empty | False | False | Present |
| Successful empty feed | Empty | False | True | None |
| Content available | Existing posts | False | True | None |
| Refresh running | Existing posts retained | True | True | None |
| Refresh failed | Existing posts retained | False | True | Present |

That last row matters. A refresh error does not have to erase useful content.

### Data class or sealed state?

A sealed type such as `Loading`, `Content`, and `Error` is useful when the screen's modes are mutually exclusive. If content can coexist with refreshing or a recoverable error, the content variant needs those fields too, or a data class can describe the combinations directly.

Neither shape is automatically better. Write the valid transitions first. Then choose a type that makes those transitions clear and invalid combinations difficult to produce.

### Read-only fields need read-only contents

`val posts: List<Post>` prevents callers from replacing the property, but does not prove that the underlying list is immutable. A repository could return a mutable list and keep changing it through another reference.

Use immutable post values and publish new list snapshots. A `toList()` copy protects the list structure; it is a shallow copy, so the elements must also be treated as immutable.

## 5. Producing state in a ViewModel

The worked example uses the earlier `Post` model and `PostRepository.loadPosts(): List<Post>` contract. The repository must be safe to call from the main thread. A `suspend` declaration alone does not move blocking work to another dispatcher.

These are teaching snippets for an existing Android project using Compose Material 3, Lifecycle ViewModel/Compose integration, coroutines, and Topic 4's Hilt setup. The following state type and ViewModel replace the earlier feed example.

```kotlin
import androidx.lifecycle.ViewModel
import androidx.lifecycle.viewModelScope
import dagger.hilt.android.lifecycle.HiltViewModel
import javax.inject.Inject
import kotlinx.coroutines.CancellationException
import kotlinx.coroutines.flow.MutableStateFlow
import kotlinx.coroutines.flow.StateFlow
import kotlinx.coroutines.flow.asStateFlow
import kotlinx.coroutines.flow.update
import kotlinx.coroutines.launch

@HiltViewModel
class FeedViewModel @Inject constructor(
    private val postRepository: PostRepository
) : ViewModel() {

    private val _uiState = MutableStateFlow(FeedUiState())
    val uiState: StateFlow<FeedUiState> = _uiState.asStateFlow()

    init {
        refresh()
    }

    // Called from the main thread by the UI.
    fun refresh() {
        if (_uiState.value.isLoading) return

        // Reserve the operation before launching the coroutine.
        _uiState.update {
            it.copy(isLoading = true, errorMessage = null)
        }

        viewModelScope.launch {
            try {
                val posts = postRepository.loadPosts().toList()
                _uiState.update {
                    it.copy(
                        posts = posts,
                        isLoading = false,
                        hasLoaded = true,
                        errorMessage = null
                    )
                }
            } catch (cancelled: CancellationException) {
                throw cancelled
            } catch (error: Exception) {
                _uiState.update {
                    it.copy(
                        isLoading = false,
                        errorMessage = "Could not refresh posts. Try again."
                    )
                }
            } finally {
                _uiState.update { it.copy(isLoading = false) }
            }
        }
    }
}
```

There are several deliberate choices here:

- The mutable flow stays private. The UI observes `StateFlow<FeedUiState>` and calls actions.
- Starting a refresh clears the previous error but retains the previous posts.
- A successful response replaces the posts with a new snapshot.
- A failed response changes the error and loading fields while keeping the posts and `hasLoaded` value.
- Cancellation is rethrown. Clearing a ViewModel is not a network failure to show to the user.
- `finally` clears the operation flag even when the coroutine is cancelled.

The duplicate-request guard assumes actions run on the main thread, as Compose callbacks do. It prevents overlapping feed loads in this example. `update` being atomic does not turn a separate check followed by an update into a lock for arbitrary background callers.

This example uses a general error message to keep the transitions visible. A production repository can expose expected failure types so the ViewModel can distinguish an authentication problem from a retryable network failure.

## 6. Connecting the state to Compose

Keep the connection to the ViewModel at the route boundary. Pass values and callbacks into the screen:

```kotlin
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.lazy.LazyColumn
import androidx.compose.foundation.lazy.items
import androidx.compose.material3.Button
import androidx.compose.material3.LinearProgressIndicator
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.runtime.getValue
import androidx.compose.ui.Modifier
import androidx.lifecycle.compose.collectAsStateWithLifecycle

@Composable
fun FeedRoute(viewModel: FeedViewModel) {
    val state by viewModel.uiState.collectAsStateWithLifecycle()

    FeedScreen(
        state = state,
        onRefresh = viewModel::refresh
    )
}

@Composable
fun FeedScreen(
    state: FeedUiState,
    onRefresh: () -> Unit
) {
    Column(modifier = Modifier.fillMaxSize()) {
        Button(
            onClick = onRefresh,
            enabled = !state.isLoading
        ) {
            Text("Refresh")
        }

        if (state.isLoading) {
            LinearProgressIndicator(Modifier.fillMaxWidth())
        }

        state.errorMessage?.let { message ->
            Text(message)
            Button(onClick = onRefresh, enabled = !state.isLoading) {
                Text("Retry")
            }
        }

        if (state.hasLoaded &&
            !state.isLoading &&
            state.errorMessage == null &&
            state.posts.isEmpty()
        ) {
            Text("No posts yet")
        }

        LazyColumn(modifier = Modifier.weight(1f)) {
            items(state.posts, key = { it.id }) { post ->
                Text(post.caption)
            }
        }
    }
}
```

Obtain the route's ViewModel from the appropriate owner using Topic 4's factory or Hilt wiring. A navigation destination can provide that owner; navigation and ViewModel scoping are the next lesson.

`collectAsStateWithLifecycle()` converts the flow into Compose state and collects while the lifecycle is at least `STARTED` by default. Include `androidx.lifecycle:lifecycle-runtime-compose` in the project, using a version compatible with the project's Lifecycle dependencies. [State and Jetpack Compose](https://developer.android.com/develop/ui/compose/state)

The UI never starts a request from the body of `FeedScreen`. Recomposition can run that body many times. The ViewModel initializes the first load; a button invokes later refreshes.

The same `FeedScreen` can render a sample `FeedUiState` in a preview without a repository or DI container. Its callbacks describe user intent.

## 7. What StateFlow guarantees

`StateFlow` fits a screen snapshot because it always has a current value and gives a new collector the latest value. Updates use equality: assigning an equal state does not produce another emission. A slow collector can skip intermediate values and receive the latest one.

That makes it useful for rendering current state, rather than recording every transition. The UI does not need to draw every intermediate loading frame. [StateFlow reference](https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines.flow/-state-flow/)

### Keep update functions pure

`MutableStateFlow.update` changes a value atomically, but its function may run more than once under contention. Put calculations inside it and perform operations outside it:

```kotlin
// A state calculation: safe to evaluate again.
_uiState.update { current ->
    current.copy(errorMessage = null)
}

// A repository write belongs in an action handler's coroutine.
// It must not be performed inside update { ... }.
```

Recording analytics or changing another mutable object inside `update` can repeat a side effect. Atomic state replacement also does not make several repository operations one transaction. [MutableStateFlow.update reference](https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines.flow/update.html)

### State and transient messages

The example's refresh error remains in state until the next refresh clears it. If the product uses a snackbar instead, model a pending message with an identity and acknowledge that identity after it is consumed. This prevents an acknowledgement for an older message from clearing a newer one.

A single message slot needs an explicit replacement policy; use a queue when every message must be presented. If showing the snackbar is interrupted, decide when the message counts as consumed.

A `SharedFlow` is another tool for notifications, with configurable replay and buffering. A flow with no replay can lose an emission while the UI has no collector. Neither `SharedFlow` nor `StateFlow` provides durable delivery or guarantees that a UI effect runs exactly once. Choose the behavior the feature needs. [UI events](https://developer.android.com/topic/architecture/ui-layer/events), [SharedFlow reference](https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines.flow/-shared-flow/)

## 8. Applying this to the bookmark feature

Return to Topic 5's `ToggleBookmarkUseCase`. Its rule stays the same: change the bookmark through `PostRepository`, then record the interaction through `AnalyticsRepository`.

State management adds a screen contract around that rule:

| Information | Owner |
|---|---|
| Actual bookmark status | Repository's authoritative post data |
| Which bookmark requests this screen has in progress | ViewModel |
| What to show when an operation fails | ViewModel's UI state |
| How the bookmark button and feedback look | Compose UI |

For example, a screen can add `pendingBookmarkIds: Set<String>` to its state. The action handler adds the post ID before launching work, calls the UseCase, handles the result, and removes the ID in `finally`. The button is disabled while its ID is pending, and the handler also guards repeated requests.

Marking the ID before launch matters for the same reason as the refresh guard: two quick taps can arrive before a coroutine gets a chance to run.

### Make both screens read the same truth

If the feed and detail screen each flip a local `isBookmarked` variable, they can disagree. Instead, update the repository, and then obtain the bookmark value from that repository:

- With a one-shot read API, explicitly reload or invalidate the relevant data after a change.
- With an observable repository, publish the updated canonical data so both screens receive it.

An optimistic UI can display a predicted result immediately, but then needs a policy for confirming or rolling it back. The pending operation is separate from the confirmed bookmark value.

### A failure can follow a successful write

Topic 5's two calls are a sequence, not an atomic transaction. The bookmark can succeed and analytics can fail afterwards. A thrown exception does not prove the bookmark is unchanged.

Read the actual post state and define how analytics failure is handled. Automatically retrying the whole `ToggleBookmarkUseCase` can toggle the bookmark back. A production retry design can use a command that sets the desired bookmark value and an appropriate idempotency policy.

### Name the race policy

The earlier refresh guard serializes loads from this ViewModel. It does not coordinate a load with a bookmark write from another screen.

If an old read completes after a newer change, decide whether to discard that result, invalidate and reload, or use a repository stream backed by a store that orders updates correctly. Observing a database does not by itself fix stale writes into that database.

For search, where a newer query normally supersedes an older query, cancellation with `flatMapLatest` or a request identity can implement the intended policy. For writes, cancelling an awaiting coroutine does not necessarily undo a server operation.

## 9. When repository data is a stream

The worked example uses one-shot reads. If the feed must react to changes made by other screens or a background sync, the repository can add an observation contract:

```kotlin
import kotlinx.coroutines.flow.Flow

interface PostRepository {
    suspend fun loadPosts(): List<Post>
    suspend fun likePost(postId: String)
    suspend fun toggleBookmark(postId: String)
    fun observePosts(): Flow<List<Post>>
}
```

The implementation can observe a Room-backed store, or expose a flow from an in-memory fake during learning. The repository owns how updates reach that store.

As an alternative to Section 5's manually updated `uiState`, a ViewModel can derive a read-only state from that flow:

```kotlin
// Inside a ViewModel that receives PostRepository.
// Imports: kotlinx.coroutines.flow.Flow, StateFlow, SharingStarted,
//          map, catch, stateIn; viewModelScope and CancellationException.
val uiState: StateFlow<FeedUiState> =
    postRepository.observePosts()
        .map<List<Post>, FeedUiState> { posts ->
            FeedUiState(
                posts = posts.toList(),
                hasLoaded = true
            )
        }
        .catch { error ->
            if (error is CancellationException) throw error
            emit(
                FeedUiState(
                    errorMessage = "Could not observe posts. Try again."
                )
            )
        }
        .stateIn(
            scope = viewModelScope,
            started = SharingStarted.WhileSubscribed(
                stopTimeoutMillis = 5_000
            ),
            initialValue = FeedUiState(isLoading = true)
        )
```

This excerpt handles read-only observation. It marks a received empty list as successfully loaded, and exposes an error state if observation fails. If the screen must retain its last content after an observation failure, model that transition explicitly as in Section 5.

The `catch` block emits an error and then that upstream collection completes. Reading `uiState.value` again or pressing a button does not restart it automatically. A retry action needs a restart trigger or a deliberate retry policy upstream of `stateIn`. [stateIn reference](https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines.flow/state-in.html)

When adding refresh or bookmark actions, keep their operation state in private flows and `combine` it with the repository's posts. If a query filters the feed, derive the displayed list from posts plus query instead of maintaining another independently editable list. [UI state production](https://developer.android.com/topic/architecture/ui-layer/state-production)

### What the sharing policy means

`stateIn` shares the upstream flow and exposes its latest result as a `StateFlow`. With the policy above:

- Observation starts when the first collector subscribes.
- After the last collector leaves, observation can continue for five seconds before it stops.
- A later collector starts observation again and receives the retained state.
- The default replay expiration keeps the cached state while this state holder exists; the five-second timeout does not clear it.

The delay can bridge a short gap during recreation. It is a tuning choice, not a required Android constant. [SharingStarted.WhileSubscribed reference](https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines.flow/-sharing-started/-companion/-while-subscribed.html)

## 10. Lifecycle and restoring small inputs

Collection and production have different lifetimes.

`collectAsStateWithLifecycle` stops collecting when the UI lifecycle drops below its active threshold. It does not automatically cancel Section 5's refresh coroutine. That coroutine belongs to `viewModelScope` and is cancelled when the ViewModel is cleared.

Section 9's `WhileSubscribed` policy additionally controls its upstream observation. It does not stop unrelated work launched elsewhere in the ViewModel. [Coroutines with lifecycle-aware components](https://developer.android.com/topic/libraries/architecture/coroutines)

For restoration, choose a mechanism that matches the state:

| Mechanism | Recomposition | Configuration recreation | System process death and task restoration |
|---|---|---|---|
| `remember` | Retained while its composition remains | Lost when the composition is recreated | Lost |
| `rememberSaveable` | Retained | Eligible saved values can be restored | Eligible saved values can be restored |
| Appropriately scoped ViewModel | Same owner keeps it | Retained with its owner/store | The instance is lost |
| ViewModel plus `SavedStateHandle` | Same owner keeps it | Retained | Eligible saved inputs can be restored into a new instance |
| Persistent storage | Data remains independently of the UI | Data remains | Data remains |

Saving state is subject to Android's saved-state and task restoration behavior. It is not a guarantee of restoration after a force-stop or user dismissal of a task. Persistent storage serves requirements that outlive that saved-state lifecycle.

### Save the inputs needed to rebuild the screen

A small query or selected post ID is a good saved-state candidate:

```kotlin
import androidx.lifecycle.SavedStateHandle
import androidx.lifecycle.ViewModel
import kotlinx.coroutines.flow.StateFlow

class FeedFilterViewModel(
    private val savedStateHandle: SavedStateHandle
) : ViewModel() {
    val query: StateFlow<String> =
        savedStateHandle.getStateFlow("feed_query", "")

    fun onQueryChanged(value: String) {
        savedStateHandle["feed_query"] = value
    }
}
```

Here the saved-state key owns the query value and its flow reflects changes. When integrating the filter into the feed, derive results from this query and repository data.

Restore the query or ID, then load or observe the posts again. Avoid saving a whole feed, bitmap data, or an in-flight loading flag as though it were durable application data. The old coroutine and ViewModel disappear with the process; a restored loading flag cannot resume that operation.

`SavedStateHandle` values must be supported by the saved-state mechanism, and writes are captured according to the host lifecycle. Use it for small restoration inputs and use storage for data that must be persisted reliably. [Saved State module for ViewModel](https://developer.android.com/topic/libraries/architecture/viewmodel/viewmodel-savedstate), [Save UI state in Compose](https://developer.android.com/develop/ui/compose/state-saving)

## 11. Common mistakes

| Mistake | Result or correction |
|---|---|
| UI receives a public `MutableStateFlow` | Any caller can change the screen snapshot; expose a read-only flow and actions |
| Mutating a list or post already held in state | Observers can miss the change; publish new snapshots with immutable elements |
| Clearing posts whenever a refresh starts | Useful content disappears; retain it when the product allows |
| Starting a load from a composable body | Recomposition can trigger repeated requests; give the operation an explicit owner |
| Treating every UI flag as ViewModel state | Presentation details become coupled to screen logic; choose ownership deliberately |
| Calling analytics inside `update` | A retried update calculation can repeat the side effect |
| Treating `StateFlow` as an event history | Slow collectors can skip intermediate states |
| Assuming `WhileSubscribed(5_000)` clears state after five seconds | It stops upstream sharing; replay expiration is a separate setting |
| Catching every exception without preserving cancellation | Normal lifecycle cancellation is reported as a user error |
| Assuming a bookmark exception means the write failed | Analytics may have failed after the write; read the actual repository state |
| Saving the entire feed in `SavedStateHandle` | Saved state becomes too large and mixes restoration with persistence |
| Assuming a failed upstream flow restarts when `value` is read | A retry needs a trigger or retry policy |

## 12. Practice and knowledge check

### Exercise 1: Trace a failed refresh

Start with `posts = [A, B]`, `hasLoaded = true`, `isLoading = false`, and no error. Call `refresh()`; the repository throws a network exception. Write the state at each transition and describe what the user sees.

<details>
<summary>Suggested answer</summary>

Starting the refresh retains A and B, sets loading to true, and clears any old error. Failure retains A and B, sets loading to false, and adds the refresh error. The user sees the existing feed plus recovery feedback. The empty-feed message is never appropriate for this sequence.

</details>

### Exercise 2: Give each value an owner

Assign these values to a composable/UI state holder, a ViewModel, a saved-state input, or the repository:

1. A heart animation's scale.
2. A request to bookmark post A being in progress.
3. Post A's confirmed bookmark status.
4. A query that should return after task restoration.
5. The visible posts matching that query.

<details>
<summary>Suggested answer</summary>

1. Local UI state or an animation object.
2. The screen ViewModel's operation state.
3. Repository data.
4. A screen input with saved-state support, such as a query in `SavedStateHandle`.
5. Derived ViewModel UI state built from repository posts and the query.

The confirmed bookmark remains shared application data even if a screen includes it in its UI snapshot.

</details>

### Exercise 3: Verify transitions with a fake

Use a fake `PostRepository` and a controlled coroutine test dispatcher to check:

- The initial load shows loading, then the returned posts.
- A successful empty response shows the empty-feed message.
- A failed first request shows an error without claiming that an empty feed loaded successfully.
- A failed refresh preserves previously loaded posts.
- A second refresh call while the fake's first request is suspended does not start a second load.
- Cancellation clears the loading flag and is not converted into the refresh error.

The ViewModel starts work in `init`, so a JVM test needs a configured test Main dispatcher before constructing it. Pause the fake with a controllable suspension to inspect the loading state and repeated-call behavior. Test the transitions and call counts, without a Hilt test graph.

For the stream alternative, keep a collector active while asserting updates. A `WhileSubscribed` flow does not start its upstream just because a test reads `value`. Coroutine test setup and broader Android testing are covered in later phases.

### Knowledge check

<details>
<summary>Does using StateFlow mean Compose state APIs are wrong inside a ViewModel?</summary>

No. Compose state can also represent screen state. StateFlow is useful here because it exposes a current snapshot and integrates with coroutine flows. Ownership, explicit transitions, and read-only access are the architectural decisions.

</details>

<details>
<summary>Does an atomic update make a bookmark-and-analytics operation atomic?</summary>

No. It atomically replaces one flow value. Repository writes, analytics, and multi-step business operations need their own consistency and failure policies.

</details>

<details>
<summary>Will stopping lifecycle collection cancel the feed refresh?</summary>

Not in Section 5. The refresh belongs to viewModelScope. Stopping UI collection and clearing the ViewModel are different lifecycle events.

</details>

<details>
<summary>Why does a bookmark retry need more thought than a feed read retry?</summary>

A write may already have succeeded before an error is reported. Repeating a toggle can undo it. Determine the confirmed state and define retry semantics for the operation.

</details>

<details>
<summary>What returns after system process death: the ViewModel, the query, or the feed?</summary>

The original ViewModel is lost. An eligible saved query can be restored into a new instance when Android restores the task. The feed is then reconstructed from repository data. Persistent storage determines which application data remains.

</details>

## 13. Interview answer and checkpoint

> State management in Android starts by choosing the owner and lifetime of each value. The repository owns shared application data, the ViewModel produces screen state and handles screen actions, and Compose renders values and sends callbacks. An immutable UI state makes loading, content, refresh, and errors explicit. A private MutableStateFlow with a public StateFlow provides a current snapshot; collectAsStateWithLifecycle connects it to Android's UI lifecycle. Stream sharing, coroutine lifetime, and saved-state restoration are separate decisions. I retain useful content during a failed refresh, read confirmed bookmark values from the repository, and restore small inputs after process death so a new state holder can rebuild the screen.

Before continuing, make sure you can:

- [ ] Choose an owner for local UI state, screen operation state, and shared data.
- [ ] Draw the state-down, actions-up path for refresh and bookmark.
- [ ] Represent an initial failure, an empty feed, and content with a refresh error.
- [ ] Expose read-only state and keep update calculations pure.
- [ ] Explain why repeated toggles and partial failures need a deliberate policy.
- [ ] Distinguish lifecycle collection, upstream sharing, and ViewModel coroutine lifetime.
- [ ] Restore a small query or post ID and rebuild data from the repository.
- [ ] Check the important transitions with fakes and controlled coroutine execution.

**Next learning step:** Navigation (Compose and XML), the next item in Phase 5's roadmap. Connect feed and detail destinations, pass a post ID, and choose the correct ViewModel owner for each screen or shared flow.

## 14. Official references

- [UI layer](https://developer.android.com/topic/architecture/ui-layer) — UI state, state holders, and unidirectional data flow.
- [UI state production](https://developer.android.com/topic/architecture/ui-layer/state-production) — one-shot and stream inputs, derived state, and sharing policies.
- [UI events](https://developer.android.com/topic/architecture/ui-layer/events) — handling user actions and representing messages in state.
- [State and Jetpack Compose](https://developer.android.com/develop/ui/compose/state) — observable state, hoisting, and lifecycle-aware collection.
- [StateFlow](https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines.flow/-state-flow/) — current values, equality, and conflation.
- [SharedFlow](https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines.flow/-shared-flow/) — replay, subscribers, and buffering behavior.
- [MutableStateFlow.update](https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines.flow/update.html) — atomic updates and repeated evaluation.
- [stateIn](https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines.flow/state-in.html) — shared state, upstream completion, and error handling.
- [SharingStarted.WhileSubscribed](https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines.flow/-sharing-started/-companion/-while-subscribed.html) — stop timeout and replay expiration.
- [Coroutines with lifecycle-aware components](https://developer.android.com/topic/libraries/architecture/coroutines) — scopes and lifecycle collection.
- [Saved State module for ViewModel](https://developer.android.com/topic/libraries/architecture/viewmodel/viewmodel-savedstate) — supported saved values and task restoration.
- [Save UI state in Compose](https://developer.android.com/develop/ui/compose/state-saving) — restoration and storage boundaries.

[Previous: Applying DI to a Second Feature](../05-DI-Second-Feature-ToggleBookmark/notes.md) · [Back to the course roadmap](../../README.md)

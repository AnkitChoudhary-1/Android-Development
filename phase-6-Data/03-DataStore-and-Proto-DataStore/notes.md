# Phase 6 — Data: DataStore & Proto DataStore

> **Topic 3:** Replace legacy `SharedPreferences` with Jetpack DataStore—covering Preferences DataStore, Proto DataStore (Protobuf and Kotlin Serialization), atomic transactions, corruption recovery, migrating from `SharedPreferences`, Hilt wiring, and testing.
>
> **Prerequisites:** [Local Persistence and SQL Foundations](../01-Local-Persistence-and-SQL-Foundations/notes.md), [Room Database](../02-Room-Database/notes.md), [Modularization](../../phase-5-Architecture/08-Modularization/notes.md), and Kotlin Coroutines/Flow basics.
>
> **Learning outcome:** Choose between Preferences DataStore, Proto DataStore, and Room; implement reactive, type-safe user preferences behind a repository interface via Hilt; handle `IOException` and `CorruptionException` safely; migrate legacy `SharedPreferences` without data loss; and unit-test DataStore repositories with `TemporaryFolder` and `runTest`.

## Table of Contents

1. [Why DataStore replaced `SharedPreferences`](#1-why-datastore-replaced-sharedpreferences)
2. [Preferences DataStore vs. Proto DataStore](#2-preferences-datastore-vs-proto-datastore)
3. [Preferences DataStore in practice](#3-preferences-datastore-in-practice)
4. [Proto DataStore: Protobuf and `kotlinx.serialization`](#4-proto-datastore-protobuf-and-kotlinxserialization)
5. [Combining DataStore with Room in a modular app](#5-combining-datastore-with-room-in-a-modular-app)
6. [Error handling, corruption recovery, migration, and security](#6-error-handling-corruption-recovery-migration-and-security)
7. [Testing DataStore repositories](#7-testing-datastore-repositories)
8. [Common mistakes](#8-common-mistakes)
9. [Practice and knowledge check](#9-practice-and-knowledge-check)
10. [Interview answer and checkpoint](#10-interview-answer-and-checkpoint)
11. [Official references](#11-official-references)

---

## 1. Why DataStore replaced `SharedPreferences`

In Topic 2, we moved our posts and bookmarks into Room. Now our app needs lightweight settings that survive process death:

- Theme selection (`SYSTEM`, `LIGHT`, `DARK`)
- Feed sort order (`NEWEST`, `OLDEST`)
- Whether onboarding has been completed
- Compact vs. expanded feed card density

Creating a Room table for four scalar flags is overkill. Historically, Android developers reached for `SharedPreferences`, which stores XML key-value files in `/data/data/<package>/shared_prefs/`. In production apps, `SharedPreferences` causes subtle and serious failures:

1. **Main-thread blocking on read:** Calling `getSharedPreferences()` starts loading the XML file asynchronously, but any `getBoolean()` or `getString()` called before that load completes **blocks the calling thread** (usually the UI thread during cold start).
2. **`apply()` still causes ANRs:** `apply()` updates memory immediately and schedules an async disk `fsync` on `QueuedWork`. When an `Activity` or `Service` transitions through `onStop()` / `onPause()`, Android blocks the main thread on `QueuedWork.waitToFinish()`—a well-known source of production ANRs.
3. **No runtime type safety:** Reading a key as `Int` when an older version stored a `String` throws a `ClassCastException` at runtime.
4. **No error or corruption signaling:** Parsing errors fail silently or crash without a structured recovery hook.
5. **No transactional API or native reactive streams:** `OnSharedPreferenceChangeListener` is stored as a `WeakReference` (easy to get garbage-collected accidentally) and does not provide coroutine `Flow` backpressure or cancellation.

**Jetpack DataStore** fixes all five issues. Built on Kotlin Coroutines and `Flow`, it performs every read and write off the main thread, persists updates atomically (write to a temporary file, `fsync`, then atomic rename), and surfaces I/O and corruption errors explicitly.

| Capability | `SharedPreferences` (Legacy) | Preferences DataStore | Proto DataStore | Room (SQLite) |
|---|---|---|---|---|
| Async API | No (`commit()` blocks; `apply()` can ANR) | `Flow` + `suspend edit {}` | `Flow` + `suspend updateData {}` | `Flow` + `suspend` DAOs |
| Main-thread safe | No | Yes (`Dispatchers.IO`) | Yes (`Dispatchers.IO`) | Yes (rejects main-thread queries) |
| Compile-time type safety | No | No (string key names) | Yes (typed schema) | Yes (KSP-verified SQL & entities) |
| Transactional writes | No | Atomic full-file update | Atomic full-file update | ACID row/table transactions |
| Partial updates & querying | No | No (rewrites whole file) | No (rewrites whole file) | Yes (`WHERE`, `JOIN`, indexes) |
| Best fit | Legacy maintenance only | Simple flat flags & settings | Typed settings/session objects | Collections & relational app data |

---

## 2. Preferences DataStore vs. Proto DataStore

DataStore ships in two flavors:

```text
Small key-value flags, quick setup?          ---> Preferences DataStore (.preferences_pb)
Typed schema, enums, nested config objects?  ---> Proto DataStore (.pb / custom format)
Queryable lists, filters, joins, >100 rows?  ---> Room (Topic 2)
```

### When to pick Preferences DataStore

- You only have a handful of independent primitives (`Boolean`, `Int`, `Long`, `Float`, `Double`, `String`, `Set<String>`, `ByteArray`).
- You want zero schema/codegen boilerplate.
- You are migrating directly from `SharedPreferences` and want a low-friction drop-in replacement.

### When to pick Proto DataStore

- Multiple settings form one cohesive state object (for example `UserPreferences(themeMode, sortOrder, compactCards, hasCompletedOnboarding)`).
- You want **compile-time type safety** (enums instead of fragile magic strings like `"DARK"` vs `"dark"`).
- You need strict forward/backward schema evolution with explicit field numbers (Protobuf) or multi-process support (`MultiProcessDataStoreFactory`).

> **Storage format detail:** Even Preferences DataStore stores its bytes on disk as a Protobuf file (`*.preferences_pb`), not XML. The difference is whether **you** define a typed schema or use dynamic `Preferences.Key<T>` entries.

---

## 3. Preferences DataStore in practice

### 3.1 Gradle setup

Keep DataStore dependencies inside a dedicated data module (for example `:data:preferences`) so `:core:*` and `:feature:*` stay storage-agnostic.

```kotlin
// data/preferences/build.gradle.kts
plugins {
    alias(libs.plugins.android.library)
    alias(libs.plugins.kotlin.android)
    alias(libs.plugins.ksp)
    alias(libs.plugins.hilt)
}

dependencies {
    implementation(project(":core:preferences"))
    implementation(libs.androidx.datastore.preferences)

    implementation(libs.hilt.android)
    ksp(libs.hilt.compiler)
}
```

### 3.2 Creating a single `DataStore<Preferences>` instance

DataStore enforces a strict invariant: **never create more than one active `DataStore` instance for the same file in the same process.** Violating this throws `IllegalStateException: There are multiple DataStores active for the same file`.

You will often see the top-level property delegate in tutorials:

```kotlin
// Simple standalone setup (harder to test or inject custom dispatchers)
val Context.userPrefsDataStore: DataStore<Preferences> by preferencesDataStore(
    name = "user_preferences"
)
```

In a Hilt-injected modular app, creating it inside a `@Singleton` Hilt `@Module` with `PreferenceDataStoreFactory.create(...)` is cleaner because you control the `CoroutineScope`, `ReplaceFileCorruptionHandler`, migrations, and file path (which makes unit testing trivial):

```kotlin
package com.example.posts.data.preferences.di

import android.content.Context
import androidx.datastore.core.DataStore
import androidx.datastore.core.handlers.ReplaceFileCorruptionHandler
import androidx.datastore.preferences.core.PreferenceDataStoreFactory
import androidx.datastore.preferences.core.Preferences
import androidx.datastore.preferences.core.emptyPreferences
import androidx.datastore.preferences.preferencesDataStoreFile
import dagger.Module
import dagger.Provides
import dagger.hilt.InstallIn
import dagger.hilt.android.qualifiers.ApplicationContext
import dagger.hilt.components.SingletonComponent
import javax.inject.Singleton
import kotlinx.coroutines.CoroutineDispatcher
import kotlinx.coroutines.CoroutineScope
import kotlinx.coroutines.SupervisorJob

@Module
@InstallIn(SingletonComponent::class)
internal object PreferencesDataStoreModule {

    @Provides
    @Singleton
    fun providePreferencesDataStore(
        @ApplicationContext context: Context,
        @IoDispatcher ioDispatcher: CoroutineDispatcher
    ): DataStore<Preferences> = PreferenceDataStoreFactory.create(
        corruptionHandler = ReplaceFileCorruptionHandler { emptyPreferences() },
        scope = CoroutineScope(ioDispatcher + SupervisorJob()),
        produceFile = { context.preferencesDataStoreFile("user_preferences") }
    )
}
```

### 3.3 Reading and writing preferences safely

Define keys as `private` constants inside the data source so raw key strings never leak out of `:data:preferences`:

```kotlin
package com.example.posts.data.preferences

import androidx.datastore.core.DataStore
import androidx.datastore.preferences.core.Preferences
import androidx.datastore.preferences.core.booleanPreferencesKey
import androidx.datastore.preferences.core.edit
import androidx.datastore.preferences.core.emptyPreferences
import androidx.datastore.preferences.core.stringPreferencesKey
import com.example.posts.core.preferences.PostSortOrder
import com.example.posts.core.preferences.ThemeMode
import com.example.posts.core.preferences.UserPreferences
import com.example.posts.core.preferences.UserPreferencesRepository
import java.io.IOException
import javax.inject.Inject
import kotlinx.coroutines.flow.Flow
import kotlinx.coroutines.flow.catch
import kotlinx.coroutines.flow.distinctUntilChanged
import kotlinx.coroutines.flow.map

internal class PreferencesDataStoreRepository @Inject constructor(
    private val dataStore: DataStore<Preferences>
) : UserPreferencesRepository {

    private object Keys {
        val THEME_MODE = stringPreferencesKey("theme_mode")
        val SORT_ORDER = stringPreferencesKey("sort_order")
        val COMPACT_CARDS = booleanPreferencesKey("compact_cards")
        val HAS_COMPLETED_ONBOARDING = booleanPreferencesKey("has_completed_onboarding")
    }

    override fun observePreferences(): Flow<UserPreferences> = dataStore.data
        .catch { error ->
            if (error is IOException) {
                emit(emptyPreferences())
            } else {
                throw error
            }
        }
        .map { prefs ->
            UserPreferences(
                themeMode = prefs[Keys.THEME_MODE].toThemeModeOrDefault(),
                sortOrder = prefs[Keys.SORT_ORDER].toSortOrderOrDefault(),
                useCompactCards = prefs[Keys.COMPACT_CARDS] ?: false,
                hasCompletedOnboarding = prefs[Keys.HAS_COMPLETED_ONBOARDING] ?: false
            )
        }
        .distinctUntilChanged()

    override suspend fun setThemeMode(mode: ThemeMode) {
        dataStore.edit { prefs ->
            prefs[Keys.THEME_MODE] = mode.name
        }
    }

    override suspend fun setSortOrder(order: PostSortOrder) {
        dataStore.edit { prefs ->
            prefs[Keys.SORT_ORDER] = order.name
        }
    }

    override suspend fun toggleCompactCards() {
        // Atomic read-modify-write inside a single edit {} transaction
        dataStore.edit { prefs ->
            val current = prefs[Keys.COMPACT_CARDS] ?: false
            prefs[Keys.COMPACT_CARDS] = !current
        }
    }

    override suspend fun markOnboardingCompleted() {
        dataStore.edit { prefs ->
            prefs[Keys.HAS_COMPLETED_ONBOARDING] = true
        }
    }
}

private fun String?.toThemeModeOrDefault(): ThemeMode =
    ThemeMode.entries.firstOrNull { it.name == this } ?: ThemeMode.SYSTEM

private fun String?.toSortOrderOrDefault(): PostSortOrder =
    PostSortOrder.entries.firstOrNull { it.name == this } ?: PostSortOrder.NEWEST
```

Notice three important production habits above:

1. **Defensive enum parsing:** Never use `ThemeMode.valueOf(raw)` blindly on persisted strings. If a future version renames or removes an enum value, `valueOf()` throws `IllegalArgumentException` and crashes on startup.
2. **Atomic read-modify-write:** `toggleCompactCards()` reads `prefs[Keys.COMPACT_CARDS]` and writes `!current` inside the **same** `edit {}` block. The `edit` transform executes atomically under a lock, so concurrent toggles cannot race and lose an update.
3. **Never catch non-`IOException` errors silently:** Re-throwing everything except `IOException` ensures `CancellationException` and programming bugs propagate properly.

---

## 4. Proto DataStore: Protobuf and `kotlinx.serialization`

When your settings object grows—or when you want compile-time guarantees rather than string keys—use **Proto DataStore** (`androidx.datastore:datastore`). It stores any typed object `T` as long as you provide a `Serializer<T>`.

### 4.1 Approach A: Protocol Buffers (Protobuf — official Android path)

Protocol Buffers gives you a compact binary format and strict schema evolution rules.

**1. Define the `.proto` schema** in `data/preferences/src/main/proto/user_preferences.proto`:

```protobuf
syntax = "proto3";

option java_package = "com.example.posts.data.preferences.proto";
option java_multiple_files = true;

enum ThemeModeProto {
  THEME_MODE_UNSPECIFIED = 0;
  THEME_MODE_SYSTEM = 1;
  THEME_MODE_LIGHT = 2;
  THEME_MODE_DARK = 3;
}

enum PostSortOrderProto {
  POST_SORT_ORDER_UNSPECIFIED = 0;
  POST_SORT_ORDER_NEWEST = 1;
  POST_SORT_ORDER_OLDEST = 2;
}

message UserPreferencesProto {
  ThemeModeProto theme_mode = 1;
  PostSortOrderProto sort_order = 2;
  bool use_compact_cards = 3;
  bool has_completed_onboarding = 4;
}
```

**Protobuf schema evolution rules (critical for shipped apps):**
- **Never change or reuse a field number.** Protobuf identifies fields on disk by their integer tag (`1`, `2`, `3`), not by name.
- **If you remove a field, mark its number `reserved`:** e.g. `reserved 5; reserved "legacy_flag";` so no teammate accidentally reuses tag `5` with an incompatible type.
- **Always reserve enum value `0` as `*_UNSPECIFIED`:** Proto3 defaults unset/unknown enum values to `0`, allowing your mapper to fall back safely to `ThemeMode.SYSTEM`.

**2. Configure Gradle with `protobuf-javalite` (or Kotlin lite):**

```kotlin
// data/preferences/build.gradle.kts
plugins {
    alias(libs.plugins.android.library)
    alias(libs.plugins.kotlin.android)
    alias(libs.plugins.protobuf)
    alias(libs.plugins.ksp)
    alias(libs.plugins.hilt)
}

protobuf {
    protoc {
        artifact = libs.protobuf.protoc.get().toString()
    }
    generateProtoTasks {
        all().forEach { task ->
            task.builtins {
                register("java") { option("lite") }
                register("kotlin") { option("lite") }
            }
        }
    }
}

dependencies {
    implementation(project(":core:preferences"))
    implementation(libs.androidx.datastore)
    implementation(libs.protobuf.kotlin.lite)
}
```

**3. Implement `Serializer<UserPreferencesProto>`:**

```kotlin
package com.example.posts.data.preferences.proto

import androidx.datastore.core.CorruptionException
import androidx.datastore.core.Serializer
import com.google.protobuf.InvalidProtocolBufferException
import java.io.InputStream
import java.io.OutputStream

internal object UserPreferencesProtoSerializer : Serializer<UserPreferencesProto> {

    override val defaultValue: UserPreferencesProto =
        UserPreferencesProto.getDefaultInstance()

    override suspend fun readFrom(input: InputStream): UserPreferencesProto {
        try {
            return UserPreferencesProto.parseFrom(input)
        } catch (exception: InvalidProtocolBufferException) {
            throw CorruptionException("Cannot read UserPreferencesProto.", exception)
        }
    }

    override suspend fun writeTo(t: UserPreferencesProto, output: OutputStream) {
        t.writeTo(output)
    }
}
```

**4. Wrap Proto DataStore behind `UserPreferencesRepository` using `updateData {}`:**

```kotlin
package com.example.posts.data.preferences

import androidx.datastore.core.DataStore
import com.example.posts.core.preferences.PostSortOrder
import com.example.posts.core.preferences.ThemeMode
import com.example.posts.core.preferences.UserPreferences
import com.example.posts.core.preferences.UserPreferencesRepository
import com.example.posts.data.preferences.proto.PostSortOrderProto
import com.example.posts.data.preferences.proto.ThemeModeProto
import com.example.posts.data.preferences.proto.UserPreferencesProto
import com.example.posts.data.preferences.proto.copy
import java.io.IOException
import javax.inject.Inject
import kotlinx.coroutines.flow.Flow
import kotlinx.coroutines.flow.catch
import kotlinx.coroutines.flow.distinctUntilChanged
import kotlinx.coroutines.flow.map

internal class ProtoUserPreferencesRepository @Inject constructor(
    private val dataStore: DataStore<UserPreferencesProto>
) : UserPreferencesRepository {

    override fun observePreferences(): Flow<UserPreferences> = dataStore.data
        .catch { error ->
            if (error is IOException) {
                emit(UserPreferencesProto.getDefaultInstance())
            } else {
                throw error
            }
        }
        .map(UserPreferencesProto::toDomain)
        .distinctUntilChanged()

    override suspend fun setThemeMode(mode: ThemeMode) {
        dataStore.updateData { current ->
            current.copy { themeMode = mode.toProto() }
        }
    }

    override suspend fun setSortOrder(order: PostSortOrder) {
        dataStore.updateData { current ->
            current.copy { sortOrder = order.toProto() }
        }
    }

    override suspend fun toggleCompactCards() {
        dataStore.updateData { current ->
            current.copy { useCompactCards = !current.useCompactCards }
        }
    }

    override suspend fun markOnboardingCompleted() {
        dataStore.updateData { current ->
            current.copy { hasCompletedOnboarding = true }
        }
    }
}

private fun UserPreferencesProto.toDomain(): UserPreferences = UserPreferences(
    themeMode = when (themeMode) {
        ThemeModeProto.THEME_MODE_LIGHT -> ThemeMode.LIGHT
        ThemeModeProto.THEME_MODE_DARK -> ThemeMode.DARK
        ThemeModeProto.THEME_MODE_SYSTEM,
        ThemeModeProto.THEME_MODE_UNSPECIFIED,
        ThemeModeProto.UNRECOGNIZED -> ThemeMode.SYSTEM
    },
    sortOrder = when (sortOrder) {
        PostSortOrderProto.POST_SORT_ORDER_OLDEST -> PostSortOrder.OLDEST
        PostSortOrderProto.POST_SORT_ORDER_NEWEST,
        PostSortOrderProto.POST_SORT_ORDER_UNSPECIFIED,
        PostSortOrderProto.UNRECOGNIZED -> PostSortOrder.NEWEST
    },
    useCompactCards = useCompactCards,
    hasCompletedOnboarding = hasCompletedOnboarding
)

private fun ThemeMode.toProto(): ThemeModeProto = when (this) {
    ThemeMode.SYSTEM -> ThemeModeProto.THEME_MODE_SYSTEM
    ThemeMode.LIGHT -> ThemeModeProto.THEME_MODE_LIGHT
    ThemeMode.DARK -> ThemeModeProto.THEME_MODE_DARK
}

private fun PostSortOrder.toProto(): PostSortOrderProto = when (this) {
    PostSortOrder.NEWEST -> PostSortOrderProto.POST_SORT_ORDER_NEWEST
    PostSortOrder.OLDEST -> PostSortOrderProto.POST_SORT_ORDER_OLDEST
}
```

`updateData {}` is transactional and atomic, just like `edit {}`: DataStore passes the latest persisted `UserPreferencesProto`, writes the returned copy to disk, and only updates its in-memory cache and emits to `Flow` collectors after the write succeeds. Notice also the explicit `UNRECOGNIZED` branch in the proto enum mappers—Proto3 can decode unknown enum tags from newer schema versions without crashing.

### 4.2 Approach B: Typed DataStore with `kotlinx.serialization`

DataStore's `Serializer<T>` interface does **not** require Protobuf. Many pure-Kotlin and Kotlin Multiplatform (KMP) teams pair `androidx.datastore:datastore-core` with `@Serializable` Kotlin data classes:

```kotlin
package com.example.posts.data.preferences

import androidx.datastore.core.CorruptionException
import androidx.datastore.core.Serializer
import java.io.InputStream
import java.io.OutputStream
import kotlinx.serialization.Serializable
import kotlinx.serialization.SerializationException
import kotlinx.serialization.json.Json

@Serializable
internal data class UserPreferencesDto(
    val themeMode: String = "SYSTEM",
    val sortOrder: String = "NEWEST",
    val useCompactCards: Boolean = false,
    val hasCompletedOnboarding: Boolean = false
)

internal object UserPreferencesJsonSerializer : Serializer<UserPreferencesDto> {

    private val json = Json {
        ignoreUnknownKeys = true
        encodeDefaults = true
    }

    override val defaultValue: UserPreferencesDto = UserPreferencesDto()

    override suspend fun readFrom(input: InputStream): UserPreferencesDto {
        return try {
            json.decodeFromString(
                deserializer = UserPreferencesDto.serializer(),
                string = input.readBytes().decodeToString()
            )
        } catch (exception: SerializationException) {
            throw CorruptionException("Unable to decode UserPreferencesDto.", exception)
        }
    }

    override suspend fun writeTo(t: UserPreferencesDto, output: OutputStream) {
        output.write(
            json.encodeToString(UserPreferencesDto.serializer(), t).encodeToByteArray()
        )
    }
}
```

| Criterion | Protobuf (`protobuf-kotlin-lite`) | `kotlinx.serialization` (JSON) |
|---|---|---|
| Setup complexity | Requires `protoc` plugin + `.proto` files | Minimal (standard Kotlin serialization plugin) |
| File size & parse speed | Compact binary, very fast | Slightly larger text, still sub-millisecond for small prefs |
| Schema safety | Field-number tags protect renames | Property renames need `@SerialName`; set `ignoreUnknownKeys = true` |
| KMP / pure Kotlin friendliness | Android/JVM focused | Seamless across Android, iOS, Desktop |

> **Important:** In both approaches, keep `UserPreferencesProto` or `UserPreferencesDto` **`internal`** to `:data:preferences` and map it to the pure-Kotlin `UserPreferences` model in `:core:preferences`. Just like Room `@Entity` classes, persistence DTOs should never leak into `:feature:*`.

---

## 5. Combining DataStore with Room in a modular app

Extending our modular posts app from Phase 5 Topic 9 and Phase 6 Topic 2:

```text
app/                   # MainActivity (applies ThemeMode), NavHost, Hilt wiring
feature/
├── posts/             # Depends on :core:posts and :core:preferences
└── bookmarks/         # Depends on :core:posts
core/
├── posts/             # Post, PostRepository
└── preferences/       # ThemeMode, PostSortOrder, UserPreferences, UserPreferencesRepository
data/
├── posts/             # DefaultPostRepository + Room (Topic 2)
└── preferences/       # DefaultUserPreferencesRepository + DataStore (Topic 3)
```

### 5.1 Pure-Kotlin contract in `:core:preferences`

```kotlin
package com.example.posts.core.preferences

import kotlinx.coroutines.flow.Flow

enum class ThemeMode { SYSTEM, LIGHT, DARK }

enum class PostSortOrder { NEWEST, OLDEST }

data class UserPreferences(
    val themeMode: ThemeMode = ThemeMode.SYSTEM,
    val sortOrder: PostSortOrder = PostSortOrder.NEWEST,
    val useCompactCards: Boolean = false,
    val hasCompletedOnboarding: Boolean = false
)

interface UserPreferencesRepository {
    fun observePreferences(): Flow<UserPreferences>
    suspend fun setThemeMode(mode: ThemeMode)
    suspend fun setSortOrder(order: PostSortOrder)
    suspend fun toggleCompactCards()
    suspend fun markOnboardingCompleted()
}
```

### 5.2 Hilt bindings in `:data:preferences`

```kotlin
package com.example.posts.data.preferences.di

import android.content.Context
import androidx.datastore.core.DataStore
import androidx.datastore.core.DataStoreFactory
import androidx.datastore.core.handlers.ReplaceFileCorruptionHandler
import androidx.datastore.dataStoreFile
import com.example.posts.core.preferences.UserPreferencesRepository
import com.example.posts.data.preferences.ProtoUserPreferencesRepository
import com.example.posts.data.preferences.proto.UserPreferencesProto
import com.example.posts.data.preferences.proto.UserPreferencesProtoSerializer
import dagger.Binds
import dagger.Module
import dagger.Provides
import dagger.hilt.InstallIn
import dagger.hilt.android.qualifiers.ApplicationContext
import dagger.hilt.components.SingletonComponent
import javax.inject.Singleton
import kotlinx.coroutines.CoroutineDispatcher
import kotlinx.coroutines.CoroutineScope
import kotlinx.coroutines.SupervisorJob

@Module
@InstallIn(SingletonComponent::class)
internal object ProtoDataStoreModule {

    @Provides
    @Singleton
    fun provideUserPreferencesDataStore(
        @ApplicationContext context: Context,
        @IoDispatcher ioDispatcher: CoroutineDispatcher
    ): DataStore<UserPreferencesProto> = DataStoreFactory.create(
        serializer = UserPreferencesProtoSerializer,
        corruptionHandler = ReplaceFileCorruptionHandler {
            UserPreferencesProto.getDefaultInstance()
        },
        scope = CoroutineScope(ioDispatcher + SupervisorJob()),
        produceFile = { context.dataStoreFile("user_preferences.pb") }
    )
}

@Module
@InstallIn(SingletonComponent::class)
internal abstract class UserPreferencesBindingsModule {

    @Binds
    @Singleton
    abstract fun bindUserPreferencesRepository(
        impl: ProtoUserPreferencesRepository
    ): UserPreferencesRepository
}
```

### 5.3 Combining Room (`PostRepository`) and DataStore (`UserPreferencesRepository`) in `FeedViewModel`

Because both repositories expose cold, reactive `Flow`s, `:feature:posts` combines them cleanly without knowing anything about SQLite or Protobuf:

```kotlin
@HiltViewModel
internal class FeedViewModel @Inject constructor(
    private val postRepository: PostRepository,
    private val preferencesRepository: UserPreferencesRepository
) : ViewModel() {

    val uiState: StateFlow<FeedUiState> = combine(
        postRepository.observePosts(),
        preferencesRepository.observePreferences()
    ) { posts, prefs ->
        // PostRepository returns newest-first from Room (Topic 2);
        // reverse for OLDEST, or push ORDER BY into SQLite for large tables (see note below).
        val orderedPosts = when (prefs.sortOrder) {
            PostSortOrder.NEWEST -> posts
            PostSortOrder.OLDEST -> posts.asReversed()
        }
        FeedUiState.Content(
            posts = orderedPosts,
            sortOrder = prefs.sortOrder,
            useCompactCards = prefs.useCompactCards
        )
    }
        .catch { error ->
            if (error is CancellationException) throw error
            emit(FeedUiState.Failed)
        }
        .stateIn(
            scope = viewModelScope,
            started = SharingStarted.WhileSubscribed(5_000),
            initialValue = FeedUiState.Loading
        )

    fun onSortOrderSelected(order: PostSortOrder) {
        viewModelScope.launch {
            preferencesRepository.setSortOrder(order)
        }
    }

    fun onToggleCompactCards() {
        viewModelScope.launch {
            preferencesRepository.toggleCompactCards()
        }
    }
}
```

Look at what happens when the user taps **Sort: Oldest** in the toolbar:
1. `FeedViewModel` calls `preferencesRepository.setSortOrder(PostSortOrder.OLDEST)`.
2. DataStore persists the update atomically off the main thread and emits the new `UserPreferences`.
3. `combine(...)` re-runs with the latest Room posts and the new `PostSortOrder`, emitting an updated `FeedUiState` to Compose.
4. On cold restart after process death, both the bookmarked posts (Room) and the chosen sort order & theme (DataStore) restore automatically.

> **Scaling note:** `combine` + in-memory ordering is fine for a few dozen posts. Once a feed grows to thousands of rows or uses pagination, use `flatMapLatest` on `preferencesRepository.observePreferences().map { it.sortOrder }.distinctUntilChanged()` to switch between indexed SQL `ORDER BY` queries inside Room instead of sorting in memory.

> **App-wide theme tip (`MainActivity`):** Keep `SplashScreen.setKeepOnScreenCondition` true until the initial `ThemeMode` emits from `MainActivityViewModel`'s `StateFlow` (which takes only a few milliseconds), rather than calling `runBlocking { dataStore.data.first() }` on the main thread. That avoids both ANRs and a light-to-dark flash on startup.

---

## 6. Error handling, corruption recovery, migration, and security

### 6.1 `CorruptionException` vs. `IOException`

- **`CorruptionException`** is thrown by your `Serializer.readFrom()` when bytes on disk are truncated or invalid (for example after a sudden power loss or an incompatible schema bug). Without a `ReplaceFileCorruptionHandler`, DataStore crashes every time the app opens. With `ReplaceFileCorruptionHandler { defaultValue }`, DataStore automatically replaces the corrupt file with a clean default value so the user can keep using the app.
- **`IOException`** is thrown on low-level file system read failures (missing permissions, full storage, I/O faults). Catch it on `dataStore.data` to fall back gracefully (or surface an error state), while **always rethrowing** `CancellationException` and unexpected runtime exceptions.

### 6.2 Migrating from legacy `SharedPreferences`

If your app already shipped with `SharedPreferences`, pass `SharedPreferencesMigration` into `PreferenceDataStoreFactory.create(...)` or `DataStoreFactory.create(...)`:

```kotlin
// Preferences DataStore migration (copies all keys or a chosen subset)
PreferenceDataStoreFactory.create(
    corruptionHandler = ReplaceFileCorruptionHandler { emptyPreferences() },
    migrations = listOf(
        SharedPreferencesMigration(
            context = context,
            sharedPreferencesName = "legacy_app_prefs",
            keysToMigrate = setOf("theme_mode", "has_completed_onboarding")
        )
    ),
    produceFile = { context.preferencesDataStoreFile("user_preferences") }
)
```

For Proto DataStore, supply a mapping lambda that converts `SharedPreferencesView` into your typed proto:

```kotlin
SharedPreferencesMigration(
    context = context,
    sharedPreferencesName = "legacy_app_prefs"
) { sharedPrefs: SharedPreferencesView, currentData: UserPreferencesProto ->
    // Only migrate if Proto DataStore does not already hold a value
    if (currentData.themeMode == ThemeModeProto.THEME_MODE_UNSPECIFIED) {
        currentData.copy {
            themeMode = sharedPrefs.getString("theme_mode", null).toThemeModeProto()
            hasCompletedOnboarding = sharedPrefs.getBoolean("has_completed_onboarding", false)
        }
    } else {
        currentData
    }
}
```

How `SharedPreferencesMigration` works under the hood:
1. Migrations run **before** the first `data` emission or `edit`/`updateData` write.
2. DataStore tracks completion so a migration runs **once**; after migrating, it removes migrated keys from the legacy `SharedPreferences` (and deletes the XML file once empty).
3. Keep the migration registered across several app releases so users upgrading from older versions still migrate cleanly.

### 6.3 Multi-process access

Standard `DataStore` assumes **single-process** access. If your app accesses preferences from two OS processes simultaneously (for example, a main app process and a separate `:remote` service process), use `MultiProcessDataStoreFactory.create(...)` with Proto DataStore. It coordinates file locks and cross-process change notifications (`FileObserver`) automatically.

### 6.4 Security: DataStore is NOT encrypted by default

Both Preferences DataStore and Proto DataStore store files in app-private storage (`/data/data/<package>/files/datastore/`). Android's sandbox isolates this directory from other apps, **but the bytes on disk are not encrypted**—Protobuf binary is compact encoding, not encryption.

- **Non-sensitive settings** (theme, sort order, onboarding flag): standard DataStore is completely fine.
- **Sensitive data** (OAuth refresh tokens, session secrets, sensitive user identifiers): encrypt the payload before writing to disk using **Google Tink (AEAD)** backed by the **Android Keystore** inside a custom `Serializer<T>` (encrypt in `writeTo`, decrypt in `readFrom`). Note that Jetpack Security's `EncryptedSharedPreferences` is deprecated, making an encrypted custom DataStore `Serializer` the modern pattern for sensitive small payloads.

---

## 7. Testing DataStore repositories

Because `DataStoreFactory.create` / `PreferenceDataStoreFactory.create` accepts a `produceFile` lambda and a `CoroutineScope`, you can test DataStore repositories on the **fast local JVM** without an emulator using JUnit's `TemporaryFolder`:

```kotlin
package com.example.posts.data.preferences

import androidx.datastore.core.handlers.ReplaceFileCorruptionHandler
import androidx.datastore.preferences.core.PreferenceDataStoreFactory
import androidx.datastore.preferences.core.emptyPreferences
import com.example.posts.core.preferences.PostSortOrder
import com.example.posts.core.preferences.ThemeMode
import com.example.posts.core.preferences.UserPreferences
import java.io.File
import kotlinx.coroutines.flow.first
import kotlinx.coroutines.test.runTest
import org.junit.Assert.assertEquals
import org.junit.Assert.assertTrue
import org.junit.Rule
import org.junit.Test
import org.junit.rules.TemporaryFolder

class PreferencesDataStoreRepositoryTest {

    @get:Rule
    val tempFolder = TemporaryFolder()

    @Test
    fun defaultsAreReturned_whenStoreIsEmpty() = runTest {
        val dataStore = PreferenceDataStoreFactory.create(
            scope = backgroundScope,
            produceFile = { File(tempFolder.root, "test_defaults.preferences_pb") }
        )
        val repository = PreferencesDataStoreRepository(dataStore)

        assertEquals(UserPreferences(), repository.observePreferences().first())
    }

    @Test
    fun setThemeModeAndSortOrder_persistsAcrossReads() = runTest {
        val dataStore = PreferenceDataStoreFactory.create(
            scope = backgroundScope,
            produceFile = { File(tempFolder.root, "test_updates.preferences_pb") }
        )
        val repository = PreferencesDataStoreRepository(dataStore)

        repository.setThemeMode(ThemeMode.DARK)
        repository.setSortOrder(PostSortOrder.OLDEST)
        repository.toggleCompactCards()

        val prefs = repository.observePreferences().first()
        assertEquals(ThemeMode.DARK, prefs.themeMode)
        assertEquals(PostSortOrder.OLDEST, prefs.sortOrder)
        assertTrue(prefs.useCompactCards)
    }

    @Test
    fun corruptFile_recoversToDefaultsViaCorruptionHandler() = runTest {
        val corruptFile = File(tempFolder.root, "test_corrupt.preferences_pb").apply {
            writeBytes(byteArrayOf(0x00, 0xFF.toByte(), 0x7F, 0x13))
        }
        val dataStore = PreferenceDataStoreFactory.create(
            corruptionHandler = ReplaceFileCorruptionHandler { emptyPreferences() },
            scope = backgroundScope,
            produceFile = { corruptFile }
        )
        val repository = PreferencesDataStoreRepository(dataStore)

        assertEquals(UserPreferences(), repository.observePreferences().first())
    }
}
```

> **Crucial testing gotcha (`backgroundScope` vs. `this`):** DataStore launches an internal actor coroutine in the `CoroutineScope` you pass to `create(...)`. If you pass `scope = this` inside `runTest`, `runTest` waits for all child coroutines to finish and fails with `UncompletedCoroutinesError`. Always pass **`scope = backgroundScope`**, which `runTest` automatically cancels once your test body finishes.

---

## 8. Common mistakes

1. **Creating multiple `DataStore` instances for the same file:** Throws `IllegalStateException` at runtime. Always scope each DataStore file as a `@Singleton` in Hilt (or a single top-level delegate).
2. **Blocking the main thread with `runBlocking { dataStore.data.first() }`:** Reintroduces the exact UI-thread disk blocking and ANR risks you migrated away from `SharedPreferences` to eliminate. Collect `Flow` asynchronously and keep the splash screen up briefly if needed.
3. **Storing large lists or relational data in DataStore:** Every `edit {}` or `updateData {}` serializes and rewrites the **entire file**. Use Room (Topic 2) for collections of posts, messages, or cached feeds.
4. **Non-atomic read-then-write:** Doing `val count = dataStore.data.first()[KEY]; dataStore.edit { it[KEY] = count + 1 }` creates a race condition between concurrent writers. Always read and transform inside a single `edit {}` or `updateData {}` lambda.
5. **Omitting `ReplaceFileCorruptionHandler`:** A single corrupted preference file will leave the user stuck in an unrecoverable startup crash loop.
6. **Assuming Protobuf means encrypted:** Protobuf is compact binary serialization, not encryption. Encrypt sensitive tokens via Tink + Android Keystore inside a custom `Serializer`.
7. **Passing `this` instead of `backgroundScope` in `runTest`:** Leaves DataStore's internal actor alive after the test ends, failing the test with `UncompletedCoroutinesError`.

---

## 9. Practice and knowledge check

1. **Sort order feature:** Add `:core:preferences` and `:data:preferences` to your modular posts app, wire `PostSortOrder` with DataStore, and combine `PostRepository.observePosts()` with `UserPreferencesRepository.observePreferences()` inside `FeedViewModel`. Force-stop the app and verify the sort order persists.
2. **Corruption test:** Write a unit test using `TemporaryFolder` that writes garbage bytes to `user_preferences.pb` and verifies `ProtoUserPreferencesRepository` recovers to `UserPreferences()` instead of throwing.
3. **SharedPreferences migration exercise:** Seed a legacy `SharedPreferences` file with `"theme_mode" = "DARK"`, attach `SharedPreferencesMigration` to your DataStore builder, and verify that reading `observePreferences().first()` returns `ThemeMode.DARK` and clears the legacy key.

<details>
<summary>Why can <code>SharedPreferences.apply()</code> still cause ANRs even though it writes asynchronously?</summary>

`apply()` enqueues the disk write on Android's `QueuedWork` queue. During lifecycle transitions such as `Activity.onStop()` or `Service.onStop()`, the framework calls `QueuedWork.waitToFinish()` on the **main thread**, blocking UI execution until all pending `fsync` writes finish on disk.

</details>

<details>
<summary>Why must you avoid reading <code>dataStore.data.first()</code> before calling <code>dataStore.edit {}</code> when updating a value derived from its previous state?</summary>

Reading with `first()` and then calling `edit {}` are two separate operations. If two coroutines execute concurrently, both can read the same stale value and overwrite each other's update. Reading the current `prefs` parameter **inside** `edit {}` or `updateData {}` guarantees atomic read-modify-write execution.

</details>

<details>
<summary>When should you choose Proto DataStore over Preferences DataStore?</summary>

Choose Proto DataStore when preferences form a typed structure (enums, nested settings, session metadata) where compile-time type safety and strict schema evolution matter, or when you need multi-process support (`MultiProcessDataStoreFactory`). Choose Preferences DataStore for a small set of flat primitive flags where schema/codegen setup isn't warranted.

</details>

---

## 10. Interview answer and checkpoint

**Sample 60-second answer:**
> "Jetpack DataStore replaces `SharedPreferences` with an asynchronous, coroutine- and `Flow`-based API that never blocks the main thread and writes atomically via temp-file swap plus `fsync`. It avoids `SharedPreferences`'s cold-start blocking reads and `apply()` `QueuedWork` ANRs. I use Preferences DataStore for small flat flags and Proto DataStore—backed by Protobuf or `kotlinx.serialization`—when I want a typed schema with compile-time safety and explicit schema evolution. In a modular app, I provide each `DataStore` as a single `@Singleton` instance via `DataStoreFactory.create` with a `ReplaceFileCorruptionHandler`, keep keys or proto DTOs `internal` to the data module behind a repository interface, and combine its `Flow` with Room queries in ViewModels. For legacy upgrades I attach `SharedPreferencesMigration`, for sensitive tokens I encrypt inside a custom `Serializer` using Tink and Android Keystore, and in JVM unit tests I isolate files with `TemporaryFolder` and pass `runTest`'s `backgroundScope`."

**Checkpoint before Topic 4 (Caching Strategies & Offline-First Architecture):**
- You can explain why `SharedPreferences` blocks the UI thread and causes `apply()` ANRs, and how DataStore eliminates both.
- You can implement both Preferences DataStore and Proto DataStore behind a storage-agnostic repository wired with Hilt.
- You know how to handle `IOException` and `CorruptionException`, migrate legacy `SharedPreferences`, encrypt sensitive payloads, and test DataStore cleanly with `TemporaryFolder` and `backgroundScope`.

---

## 11. Official references

- [DataStore overview](https://developer.android.com/topic/libraries/architecture/datastore) — Preferences DataStore, Proto DataStore, migrations, and multi-process support.
- [DataStore Codelab: Preferences DataStore](https://developer.android.com/codelabs/android-preferences-datastore) — hands-on migration from `SharedPreferences` to Preferences DataStore.
- [DataStore Codelab: Proto DataStore](https://developer.android.com/codelabs/android-proto-datastore) — defining `.proto` schemas, serializers, and typed `updateData {}` transactions.
- [Now in Android: DataStore implementation](https://github.com/android/nowinandroid) — production modular reference combining Proto DataStore with Room and Hilt.

[Previous: Room Database](../02-Room-Database/notes.md) · [Back to the course roadmap](../../README.md)

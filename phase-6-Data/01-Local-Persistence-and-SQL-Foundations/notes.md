# Phase 6 — Data: Local Persistence and SQL Foundations

> **Topic 1:** Understand why apps persist data locally, how to choose between Android storage options, and how relational SQL databases work before introducing Room and DataStore.
>
> **Prerequisites:** [Repository Pattern](../../phase-5-Architecture/02-Repository-Pattern/notes.md), [Scalable App Structure](../../phase-5-Architecture/09-Scalable-App-Structure/notes.md), Kotlin data classes, and Coroutines/Flow basics.
>
> **Learning outcome:** Choose the right local storage mechanism for a given piece of data, write and read core SQL queries (`SELECT`, `INSERT`, `UPDATE`, `DELETE`, `JOIN`, indexes), and explain how local storage plugs behind a repository without changing UI or domain code.

## Table of Contents

1. [From in-memory state to persistent data](#1-from-in-memory-state-to-persistent-data)
2. [Choosing the right Android storage tool](#2-choosing-the-right-android-storage-tool)
3. [How SQLite works on Android](#3-how-sqlite-works-on-android)
4. [Core SQL foundations](#4-core-sql-foundations)
5. [Relationships, indexes, and performance basics](#5-relationships-indexes-and-performance-basics)
6. [Plugging persistence behind `PostRepository`](#6-plugging-persistence-behind-postrepository)
7. [Common mistakes](#7-common-mistakes)
8. [Practice and knowledge check](#8-practice-and-knowledge-check)
9. [Interview answer and checkpoint](#9-interview-answer-and-checkpoint)
10. [Official references](#10-official-references)

---

## 1. From in-memory state to persistent data

In Phase 5, our `DefaultPostRepository` kept posts and bookmark flags in memory (for example, inside a `MutableStateFlow`). That solved screen consistency while the app was alive, but in-memory storage disappears the moment the OS kills the app process.

Real apps need local persistence for four practical reasons:

1. **Process death and cold starts:** Android reclaims background app processes aggressively. User preferences, drafts, and saved items must survive restarts.
2. **Offline and flaky-network support:** A feed or messaging app should still show previously fetched content in a subway or airplane mode.
3. **Perceived performance:** Reading from local disk takes milliseconds; waiting on a network round-trip takes hundreds of milliseconds to seconds.
4. **Structured querying:** In-memory lists work for 20 items, not for filtering, sorting, searching, and paginating 50,000 messages or posts.

> **Key idea from Phase 5:** Swapping in-memory storage for disk storage is an implementation detail of `:data:posts`. Neither `:core:posts` nor `:feature:*` should know whether `PostRepository` reads from memory, SQLite, or DataStore.

---

## 2. Choosing the right Android storage tool

Android provides several storage mechanisms. Picking the wrong one causes either unnecessary boilerplate or data corruption and jank.

| Storage Option | Best For | Data Shape | Threading & API | Avoid For |
|---|---|---|---|---|
| **Preferences DataStore** | Small key-value settings (theme, onboarding flag, sort order) | Flat `key -> primitive` pairs | Async `Flow` + `suspend` `edit {}` | Large datasets, relational data, partial updates |
| **Proto DataStore** | Typed settings/session objects (user preferences, auth metadata) | Typed schema (Protobuf / Kotlin serialization) | Async `Flow` + `suspend` `updateData {}` | Querying/filtering collections |
| **Room (SQLite)** | Structured, relational, queryable app data (posts, messages, users, cache) | Tables with rows, columns, and relations | SQLite + compile-time verified DAOs (`Flow` / `suspend`) | Tiny boolean flags or raw media blobs |
| **App-specific Files** (`filesDir` / `cacheDir`) | Images, audio, PDFs, large binary downloads | Unstructured byte streams | `File` / `Okio` on `Dispatchers.IO` | Structured records you need to query |
| **`SharedPreferences` (Legacy)** | Legacy codebases only | Flat key-value XML | Synchronous reads, `apply()`/`commit()` quirks | New code (blocks main thread on load/fsync, no type-safe error handling) |

### Rule of thumb

- **Settings / flags / small typed config** -> **DataStore**
- **Collections of domain records you filter, sort, join, or paginate** -> **Room (SQLite)**
- **Large binary files (photos, videos, downloaded packs)** -> **Files on disk**, storing only their **file path / URI** in SQLite

---

## 3. How SQLite works on Android

SQLite is an embedded relational database engine shipped directly inside Android. Unlike PostgreSQL or MySQL, there is **no separate database server**: the entire database lives in a file inside your app's private storage (`/data/data/<package>/databases/<name>.db`).

### Important SQLite characteristics on Android

- **ACID transactions:** Writes are atomic, consistent, isolated, and durable. If the app crashes mid-write, the database does not end up half-updated.
- **WAL (Write-Ahead Logging):** Enabled by default in modern Room/Android SQLite. Readers do not block writers and writers do not block readers, which makes concurrent `Flow` observations smooth.
- **Single-writer lock:** Even with WAL, only one write transaction commits at a time. Keeping write transactions short avoids contention.
- **Main-thread safety:** Disk I/O on the UI thread causes dropped frames (jank) and ANRs. Database work must always run off the main thread (via `suspend` functions or `Flow` on an I/O dispatcher).

Why learn SQL if Room generates boilerplate? Because **Room does not hide SQL**—you write SQL inside `@Query`, debug slow queries with `EXPLAIN QUERY PLAN`, and write SQL migrations when schemas change.

---

## 4. Core SQL foundations

Suppose our posts app from Phase 5 needs persistent storage for **authors**, **posts**, and **bookmarks**.

### 4.1 Defining tables (`CREATE TABLE`)

A **table** is a structured grid of **columns** (fields with types) and **rows** (records).

```sql
CREATE TABLE authors (
    id TEXT NOT NULL PRIMARY KEY,
    name TEXT NOT NULL,
    avatar_url TEXT
);

CREATE TABLE posts (
    id TEXT NOT NULL PRIMARY KEY,
    author_id TEXT NOT NULL,
    title TEXT NOT NULL,
    body TEXT NOT NULL,
    is_bookmarked INTEGER NOT NULL DEFAULT 0,
    created_at_epoch_ms INTEGER NOT NULL,
    FOREIGN KEY (author_id) REFERENCES authors(id) ON DELETE CASCADE
);
```

Notice SQLite's core storage types:
- `TEXT` — UTF-8 strings (`id`, `title`)
- `INTEGER` — signed integers, also used for booleans (`0` / `1`) and epoch timestamps
- `REAL` — floating-point numbers
- `BLOB` — raw bytes (generally avoided for large media; store file paths instead)

### 4.2 Inserting and upserting (`INSERT`)

```sql
INSERT INTO authors (id, name, avatar_url)
VALUES ('a1', 'Ankit', 'https://example.com/a1.png');

-- Upsert: insert or update if the primary key already exists (common when syncing network data)
INSERT INTO posts (id, author_id, title, body, is_bookmarked, created_at_epoch_ms)
VALUES ('p1', 'a1', 'Why SQLite?', 'Local persistence basics...', 0, 1765800000000)
ON CONFLICT(id) DO UPDATE SET
    title = excluded.title,
    body = excluded.body;
```

Notice how `ON CONFLICT(id) DO UPDATE` updates `title` and `body` from the network **without overwriting** the user's local `is_bookmarked` flag.

### 4.3 Querying (`SELECT`, `WHERE`, `ORDER BY`, `LIMIT`)

```sql
-- Fetch the 20 newest bookmarked posts
SELECT id, title, created_at_epoch_ms
FROM posts
WHERE is_bookmarked = 1
ORDER BY created_at_epoch_ms DESC
LIMIT 20;
```

- `SELECT` picks only the columns you need (avoid `SELECT *` on wide tables when a list screen only needs `id` and `title`).
- `WHERE` filters rows before returning them.
- `ORDER BY` sorts results (`DESC` newest-first, `ASC` oldest-first).
- `LIMIT` caps result size—essential for pagination and memory safety.

### 4.4 Updating and deleting (`UPDATE`, `DELETE`)

Always include a `WHERE` clause unless you intentionally want to modify every row in the table.

```sql
-- Toggle bookmark for a specific post
UPDATE posts
SET is_bookmarked = 1 - is_bookmarked
WHERE id = 'p1';

-- Delete old unbookmarked cached posts
DELETE FROM posts
WHERE is_bookmarked = 0
  AND created_at_epoch_ms < 1765000000000;
```

### 4.5 Combining tables (`JOIN`)

In a normalized schema, `posts` stores `author_id` instead of duplicating the author's `name` and `avatar_url` on every post row. A `JOIN` recombines them at query time:

```sql
SELECT
    p.id,
    p.title,
    p.is_bookmarked,
    a.name AS author_name,
    a.avatar_url AS author_avatar_url
FROM posts AS p
INNER JOIN authors AS a ON p.author_id = a.id
ORDER BY p.created_at_epoch_ms DESC;
```

- `INNER JOIN` returns posts that have a matching row in `authors`.
- `LEFT JOIN` returns all posts even if the matching `authors` row is missing (author columns become `NULL`).

---

## 5. Relationships, indexes, and performance basics

### 5.1 Common relationship shapes

| Relationship | Example | How SQL models it |
|---|---|---|
| **One-to-One** | User <-> UserProfile | Same primary key, or `UNIQUE` foreign key on the child table |
| **One-to-Many** | Author -> Posts | Foreign key `author_id` on the `posts` ("many") table |
| **Many-to-Many** | Posts <-> Tags | A **junction table** `post_tags(post_id, tag_id)` with composite primary key `(post_id, tag_id)` |

### 5.2 Why indexes matter

Without an index, `WHERE is_bookmarked = 1` or `WHERE author_id = 'a1'` forces SQLite to perform a **full table scan**—reading every row in `posts`.

An **index** is a separate sorted lookup structure (a B-tree) that lets SQLite jump directly to matching rows:

```sql
CREATE INDEX idx_posts_author_id ON posts(author_id);
CREATE INDEX idx_posts_bookmarked_created ON posts(is_bookmarked, created_at_epoch_ms DESC);
```

- **Always index foreign keys** (`author_id`) used in `JOIN`s and `WHERE` clauses.
- **Trade-off:** Indexes speed up `SELECT` queries, but slightly slow down `INSERT`/`UPDATE`/`DELETE` and use extra disk space because SQLite must update the index on every write.

### 5.3 Transactions for batch operations

Inserting 500 posts one by one without a transaction triggers 500 separate disk syncs. Wrapping them in a single transaction commits all 500 in one atomic step:

```sql
BEGIN TRANSACTION;
-- 500 INSERT / UPSERT statements
COMMIT;
```

In Room, methods annotated with `@Transaction` or bulk `@Insert` handle this automatically.

---

## 6. Plugging persistence behind `PostRepository`

Recall our modular layout from Phase 5 Topic 9:

```text
app/                   # Hilt bindings, top-level navigation
feature/posts/         # Depends ONLY on :core:posts
feature/bookmarks/     # Depends ONLY on :core:posts
core/posts/            # Post, PostRepository interface
data/posts/            # DefaultPostRepository + local storage (Room / DataStore)
```

When `:data:posts` moves from an in-memory `MutableStateFlow<List<Post>>` to SQLite/Room:

1. **`:core:posts` does not change:** `PostRepository.observePosts(): Flow<List<Post>>` and `toggleBookmark(postId: String)` keep the exact same signatures.
2. **`:feature:posts` and `:feature:bookmarks` do not change:** ViewModels still collect `Flow` and call `suspend` repository methods.
3. **Database entities stay inside `:data:posts`:** A `PostEntity` (table columns, `@Entity`, `@PrimaryKey`) maps to the domain `Post` model inside `:data:posts` so UI modules never depend on database annotations.

---

## 7. Common mistakes

1. **Storing large lists in DataStore or `SharedPreferences`:** Serializing a JSON array of 1,000 posts into a single key forces full-file rewrites on every tiny edit. Use SQLite/Room for collections.
2. **Running queries on the main thread:** Blocks UI rendering and causes ANRs. Always use `suspend` functions or `Flow` collected off the main thread.
3. **No `LIMIT` on list queries:** Loading 50,000 rows into a `List<Post>` at once causes OOM crashes and slow frames; pair `ORDER BY` with `LIMIT` (and later, Paging 3).
4. **Replacing local user state during network sync:** Using naive `INSERT OR REPLACE` deletes the old row and re-inserts a new one, wiping out `is_bookmarked` or triggering cascading deletes on child tables. Prefer `ON CONFLICT ... DO UPDATE`.
5. **Leaking database entities into UI:** Exposing Room `@Entity` classes directly to Compose screens couples your UI to your table schema.

---

## 8. Practice and knowledge check

1. **Storage selection:** For each item below, pick Preferences DataStore, Proto DataStore, Room, or File storage:
   - User's dark mode setting (`SYSTEM`, `LIGHT`, `DARK`)
   - Offline cache of 2,000 chat messages with search and unread counts
   - A downloaded 40 MB podcast episode
   - A structured user session object (`userId`, `tokenExpiresAt`, `tier`)
2. **SQL exercise:** Write a SQL query on the `posts` and `authors` tables from Section 4 that returns the 10 most recent posts by author `'a1'`, including `author_name`.
3. **Conflict exercise:** Explain why `INSERT OR REPLACE` is dangerous on a `posts` table that has `ON DELETE CASCADE` children (such as `comments`), and how `ON CONFLICT(id) DO UPDATE` avoids the bug.

---

## 9. Interview answer and checkpoint

**Sample 60-second answer:**
> "On Android, I choose local storage by data shape: DataStore for small key-value or typed preferences via `Flow`, Room/SQLite for structured or queryable collections, and app-private files for large binary media with paths stored in the database. SQLite runs embedded in-process with WAL mode and ACID transactions, so we keep writes short, index foreign keys and common filter columns, and run all I/O off the main thread. In clean architecture, database entities and DAOs stay encapsulated inside the data module and map to domain models behind the repository interface, so ViewModels and Compose screens remain completely unaware of the storage engine."

**Checkpoint before [Topic 2 (Room Database)](../02-Room-Database/notes.md):**
- You can explain when to pick DataStore vs. Room vs. Files.
- You can write `CREATE TABLE`, `SELECT ... JOIN ... WHERE ... ORDER BY ... LIMIT`, `UPDATE`, `DELETE`, and `ON CONFLICT DO UPDATE`.
- You understand why indexes and transactions matter for mobile performance.

---

## 10. Official references

- [App data and files overview](https://developer.android.com/training/data-storage)
- [DataStore documentation](https://developer.android.com/topic/libraries/architecture/datastore)
- [Save data in a local database using Room](https://developer.android.com/training/data-storage/room)
- [SQLite language documentation](https://www.sqlite.org/lang.html)

[Next: Room Database](../02-Room-Database/notes.md) · [Back to the course roadmap](../../README.md)

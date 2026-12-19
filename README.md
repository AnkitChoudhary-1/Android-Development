# Android Development

[![Android](https://img.shields.io/badge/Android-Roadmap-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://github.com/AnkitChoudhary-1/Android-Development)
[![Kotlin](https://img.shields.io/badge/Kotlin-Mastery-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)](https://github.com/AnkitChoudhary-1/Android-Development)
[![Status](https://img.shields.io/badge/Status-In%20Progress-FF4500?style=for-the-badge)](https://github.com/AnkitChoudhary-1/Android-Development)
[![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)](#license)

---

## Table of Contents

- [Overview](#overview)
- [Why This Course](#why-this-course)
- [Roadmap](#roadmap)
- [Repository Structure](#repository-structure)
- [How to Use This Repo](#how-to-use-this-repo)
- [Roadmap Diagram](#roadmap-diagram)
- [Contributing](#contributing)
- [License](#license)

---

## Overview

> **Started:** August 5, 2026

This repository is a structured, ground-up curriculum covering low-level computer fundamentals, advanced Kotlin concurrency, Jetpack Compose, system design, and production-grade Android architecture.


**Prerequisites:** none beyond basic programming familiarity — Phase 0 assumes no prior computer science background and builds up from there.

**Time commitment:** this is a deep, comprehensive course — expect roughly 1–1.5 years of consistent, active study to complete it end to end.

**Maintenance:** new phases and notes are added regularly as the course develops.

## Why This Course

Top tech companies rarely test whether you can wire up a button and an API call. They evaluate:

| Area | What's Tested |
|---|---|
| **Low-level fundamentals** | CPU cache locality, memory allocation, leaks, thread safety |
| **Async concurrency** | Kotlin Coroutines, Channels, StateFlow/SharedFlow, backpressure |
| **System architecture** | MVVM, MVI, Clean Architecture, SOLID, Dependency Injection |
| **Modern UI** | Jetpack Compose recomposition, layout phases, state hoisting, custom modifiers |
| **Mobile system design** | Offline-first caching, real-time sync, media streaming, SDK design |

This course is structured around those exact evaluation areas.

## Roadmap

A 16-phase path from absolute fundamentals to interview-ready, matching [`Roadmap.png`](./Roadmap.png).

| Phase | Title | Focus | Status |
|---|---|---|---|
| 0 | Become a Computer Engineer | CPU, RAM, storage, processes/threads, networking basics, Git, Linux | ✅ Completed |
| 1 | Kotlin Mastery | Null safety, collections, OOP, sealed classes, coroutines, Flow, generics | ✅ Completed |
| 2 | Android Foundations | Activity/Intent/Manifest, app lifecycle, process management, config changes | ✅ Completed |
| 3 | Jetpack Compose | Composables, state, side effects, lists, gestures, animations, performance | ✅ Completed |
| 4 | Real UI Engineering | Clones of Spotify, WhatsApp, Telegram, Instagram, Google Photos, and more | 🟢 In Progress |
| 5 | [Architecture](./phase-5-Architecture/01-Why-MVVM-Exists/notes.md) | MVVM, Repository pattern, UseCases, Clean Architecture, Hilt, state management, navigation, modularization, scalable app structure | ✅ Completed |
| 6 | [Data](./phase-6-Data/01-Local-Persistence-and-SQL-Foundations/notes.md) | Room, DataStore, SQL, caching strategies, offline-first, pagination | 🟢 In Progress |
| 7 | Networking | REST, Retrofit/OkHttp, serialization, auth/JWT, multipart, WebSockets | ⚪ Planned |
| 8 | Coroutines & Flow | Suspending functions, dispatchers, structured concurrency, cancellation | ⚪ Planned |
| 9 | Performance | Memory leaks, recomposition, jank, profilers, baseline profiles | ⚪ Planned |
| 10 | Testing | Unit/UI/integration testing, mocking, TDD | ⚪ Planned |
| 11 | Android Internals | Binder/IPC, AIDL, ART, DEX, APK, Gradle, R8, JNI | ⚪ Planned |
| 12 | System Design (Android) | How WhatsApp, Spotify, Instagram, Maps, and notifications work at scale | ⚪ Planned |
| 13 | Open Source | Reading code, forking, PRs, code review, commit hygiene | ⚪ Planned |
| 14 | Professional Android | Play Store deployment, CI/CD, Fastlane, Crashlytics, release management | ⚪ Planned |
| 15 | Interview Preparation | Android interview questions, LLD, machine coding, DSA, resume/GitHub prep | ⚪ Planned |

Each phase builds on the last — fundamentals first, then language mastery, then framework depth, then architecture and scale.

### Phase 5 — Architecture notes

| Step | Notes |
|---|---|
| 1 | [Why MVVM Exists](./phase-5-Architecture/01-Why-MVVM-Exists/notes.md) |
| 2 | [Repository Pattern](./phase-5-Architecture/02-Repository-Pattern/notes.md) |
| 3 | [UseCases and Clean Architecture](./phase-5-Architecture/03-UseCases-and-Clean-Architecture/notes.md) |
| 4 | [Wiring a UseCase into a ViewModel: Manual DI, then Hilt](./phase-5-Architecture/04-UseCase-ViewModel-DI/notes.md) |
| 5 | [Applying DI to a Second Feature: ToggleBookmark](./phase-5-Architecture/05-DI-Second-Feature-ToggleBookmark/notes.md) |
| 6 | [State Management](./phase-5-Architecture/06-State-Management/notes.md) |
| 7 | [Navigation (Compose and XML)](./phase-5-Architecture/07-Navigation/notes.md) |
| 8 | [Modularization](./phase-5-Architecture/08-Modularization/notes.md) |
| 9 | [Scalable App Structure](./phase-5-Architecture/09-Scalable-App-Structure/notes.md) |

### Phase 6 — Data notes

| Step | Notes |
|---|---|
| 1 | [Local Persistence and SQL Foundations](./phase-6-Data/01-Local-Persistence-and-SQL-Foundations/notes.md) |
| 2 | [Room Database](./phase-6-Data/02-Room-Database/notes.md) |
| 3 | [DataStore and Proto DataStore](./phase-6-Data/03-DataStore-and-Proto-DataStore/notes.md) |

## Repository Structure

```text
Android-Development/
├── LICENSE
├── README.md
├── Roadmap.png
├── phase-0-computer-engineer/     # 7 topics (notes + diagrams)
├── phase-1-kotlin/                # 8 topics (notes + diagrams + Kotlin projects)
├── phase-2-Android-Foundation/    # 6 topics (notes + diagrams)
├── phase-3-jetpack-compose/       # 8 topics (notes + diagrams)
├── phase-4-Real-UI-Engineering/   # Spotify, WhatsApp, Telegram, Instagram UI clones
├── phase-5-Architecture/          # 9 topics (MVVM, Clean Architecture, DI, modularization)
├── phase-6-Data/                  # Room, DataStore, SQL, caching, offline-first, pagination
└── ...                            # Phases 7–15, added as the course progresses
```

Each phase folder contains numbered topic folders with notes, code examples, and supporting diagrams for that stage of the roadmap.

## How to Use This Repo

1. **Clone the repository:**
   ```bash
   git clone https://github.com/AnkitChoudhary-1/Android-Development.git
   ```
2. **Start at Phase 0** — even if you already know some Android, the fundamentals phases fill in the gaps most tutorials skip.
3. **Work through each phase in order.** The curriculum is cumulative — later phases assume the concepts from earlier ones.
4. **Star ⭐ the repo** to keep track of new phases as they're published.

## Roadmap Diagram

![Android Development Roadmap](./Roadmap.png)

## Contributing

This is primarily a personal learning-in-public project, but feedback, corrections, and suggestions are welcome:

- Found an error or outdated info? Open an [issue](https://github.com/AnkitChoudhary-1/Android-Development/issues).
- Have a suggestion for a topic or resource? Issues and discussions are the best place to raise it.

## License

Licensed under the [MIT License](LICENSE).

---

<p align="center">Made for aspiring Android engineers. Star ⭐ this repository to follow along.</p>

<p align="center"><sub>Diagrams and infographics in this repository were created with ChatGPT.</sub></p>

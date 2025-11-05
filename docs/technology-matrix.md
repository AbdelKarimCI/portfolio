# Technology & Pattern Matrix

Inspired by the Stack Overflow Developer Survey 2025, this document maps the languages, frameworks, tooling and recurring architectural patterns used across the billing-suite repositories. It complements the high-level portfolio overview with a quick way to spot where each technology is showcased.

## Languages & Runtimes

| Language / Runtime | Primary Repos | Usage Highlights |
| --- | --- | --- |
| C# /.NET 8-9 | `abp`, `aws`, `azure`, `blazor`, `clean-architecture`, `dotnet-core`, `maui` | REST APIs, background workers, Blazor Web Apps, MAUI hybrid clients, cloud integrations |
| C# /.NET Framework 4.8.1 | `dotnet-framework` | Legacy modernization with MVC, WebForms, Web API, WCF, WinForms, WPF |
| TypeScript / JavaScript | `angular`, `nextjs`, `nodejs`, `react`, `react-native`, `vue` | Modern SPA, SSR, CLI and desktop apps, reusable domain packages |
| Java | `android`, `java` | Android (Jetpack Compose / legacy Java), Spring-style REST demos |
| Kotlin | `android`, `kotlin` | Mobile Compose client, coroutines, Ktor/CLI samples |
| Swift | `ios`, `swift` | SwiftUI, Combine, concurrency, server-to-client sync |
| Objective-C | `objective-c` | Classic iOS client modernization (URLSession, widgets) |
| Dart | `flutter` | Flutter 3.22 multi-platform suite (Material 3, Shelf API) |
| Go | `go` | Go 1.24 service + CLI + desktop (iterators, generics, Fyne UI) |
| Rust | `rust` | Actix-Web, Rocket, CLI (Clap 4), GTK4 desktop |
| Python | `python` | FastAPI, Flask, Typer CLI, analytics pipelines |
| Ruby | `ruby` | Roda APIs, CLI tooling, shared filtering services |
| PHP | `php` | Laravel 11 API + Vue reports, Sanctum authentication |
| Lua | `lua` | Lua 5.4 domain/core, REST API (LuaSocket), IUP desktop |
| COBOL | `cobol` | Enterprise COBOL 2025 full billing stack + .NET bridge |
| C | `c` | C23 console, REST server, Win32 desktop, dynamic modules |
| C++ | `cpp` | C++20 REST service (Boost.Beast), Qt desktop, CLI |
| F# | `fsharp` | F# 9 minimal APIs, SSE feeds, domain pipelines |
| R | `r` | R 4.5 analytics hub, plumber API, Shiny insights |

## Frameworks, Libraries & Tooling

| Technology | Category | Repos | Notes |
| --- | --- | --- | --- |
| ASP.NET Core / Minimal APIs | Backend | `abp`, `aws`, `azure`, `blazor`, `dotnet-core` | REST services, background processing, workers |
| Blazor United & MAUI | Front-end / Desktop | `blazor`, `maui` | Hybrid web/native UI, shared Razor Class Libraries |
| Angular 20 | SPA | `angular` | Signals, standalone APIs, builder, Electron integration |
| React 19 & Vite 5/6 | SPA | `react`, `nextjs`, `nodejs` | SSR, data fetching (`use`), CLI + desktop shells |
| React Native 0.82 + Expo 52 | Mobile / Cross-platform | `react-native` | Compose-like UI, Expo ecosystem, Detox E2E |
| Flutter 3.22 | Mobile / Cross-platform | `flutter` | Material 3, responsive navigation, Shelf backend |
| Jetpack Compose | Mobile Android | `android` | API 35 adaptive layouts, Kotlin 2.1 coroutines |
| SwiftUI / Combine | Mobile iOS | `ios`, `swift` | Multi-channel snapshots, concurrency |
| Electron 29-32 | Desktop | `nodejs`, `react`, `react-native`, `nextjs` | Desktop shells exposing billing APIs |
| Express 4/5 | Backend Node.js | `nodejs`, `react`, `nextjs` | REST, SSE, audit streams |
| FastAPI / Typer | Backend & CLI Python | `python` | Unified domain snapshots, CLI interfaces |
| Actix-Web / Rocket | Backend Rust | `rust` | Multi-service (REST, CLI, desktop) |
| Terraform / AWS CDK / GitHub Actions | DevOps | `aws`, `azure`, `abp`, `react-native` | Pipelines, infrastructure as code, managed tests |

## Architectural & Design Patterns

| Pattern / Practice | Key Repos | Notes |
| --- | --- | --- |
| Clean Architecture / Onion | `clean-architecture`, `dotnet-core`, `nodejs` | Domain-centric layers, dependency inversion, testing strategy |
| Domain-Driven Design & Event Logging | `nodejs`, `abp`, `aws` | Audit/event streams, aggregates, repositories |
| CQRS / Mediator | `clean-architecture`, `abp` | Separation of commands/queries with MediatR |
| Hexagonal / Ports & Adapters | `go`, `rust`, `python` | Interfaces for persistence, services, CLI/API adapters |
| Microservices & Cloud-native | `aws`, `azure`, `cobol` | Workers, Functions, containerized services |
| Offline-first & Synchronization | `react-native`, `maui`, `flutter` | Local caches, sync commands, SSE updates |
| Infrastructure as Code | `aws`, `azure` | Terraform modules, Bicep/ARM, GitHub Actions deployment |

> Tip: use the table as a starting point to explore combinations—e.g. compare how Clean Architecture is implemented in `.NET`, Node.js and Go, or how React, React Native and Blazor tackle the same billing domain across clients.

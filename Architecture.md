# Architecture

## Why DDD?

Polyglot AI uses Domain-Driven Design with strict bounded contexts. The primary reason
is **AI agent safety**: with 3 developers and multiple AI agents working simultaneously,
clear, enforceable boundaries prevent agents from accidentally coupling contexts together.

See [ADR 0001](https://github.com/guilherme-andrade/polyglot-ai/blob/main/docs/architecture/adr/0001-monorepo-with-ddd.md)
for the full rationale.

## Repository structure

```
polyglot-ai/
├── app/          React Native (Expo) mobile app
├── server/       Java 21 + Spring Boot backend
├── docs/         Specs, architecture, ADRs, manifesto
├── terraform/    Infra-as-code
├── ansible/      Server configuration
└── .github/      CI/CD workflows
```

## Bounded contexts

The server is organized into six bounded contexts. Each context owns its own models,
repository interfaces, application services, and API contracts.

| Context | Responsibility |
|---------|---------------|
| `user` | Accounts, profiles, preferences |
| `curriculum` | Skill assessment, curriculum generation, progress |
| `content` | Content catalog, metadata, search |
| `lesson` | Lesson generation, exercises, scheduling |
| `gamification` | XP, streaks, leaderboards, achievements |
| `analytics` | Usage metrics, learning analytics |

## Layers within each context

Each bounded context follows a strict 4-layer structure:

```
com.polyglotai.<context>/
├── domain/          Entities, value objects, domain services, repository interfaces
│                    Zero framework dependencies. Pure Java.
├── application/     Use cases and application services. Orchestrates domain objects.
│                    Depends only on domain interfaces, never on infrastructure.
├── infrastructure/  Repository implementations, JPA entities, API clients.
│                    Implements interfaces defined in the domain layer.
└── interfaces/      REST controllers, DTOs, mappers.
                     Domain objects never leak past this layer.
```

## Cross-context rules

These are enforced by ArchUnit at build time:

1. Contexts **never** import each other's `domain` or `infrastructure` packages
2. Cross-context communication goes through **application services or domain events**
3. Every interface layer exposes **DTOs** — domain objects never leak outward
4. No shared kernel without an **explicit spec**

## App structure

The mobile app follows a feature-based structure:

```
app/src/
├── app/             Expo Router file-based routes
├── features/        Feature modules (self-contained)
│   ├── lesson/
│   ├── profile/
│   ├── curriculum/
│   └── onboarding/
├── components/      Shared UI components (design system)
├── hooks/           Shared hooks
├── services/        API client, auth
├── stores/          Zustand stores
└── lib/             Utilities, types, constants
```

Rules:
- Features are self-contained — never import from another feature
- API calls go through TanStack Query hooks
- File-based routing via Expo Router

## ADRs

All Architecture Decision Records live in
[`docs/architecture/adr/`](https://github.com/guilherme-andrade/polyglot-ai/tree/main/docs/architecture/adr).
Start there for the rationale behind every major choice.

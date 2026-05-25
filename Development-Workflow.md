# Development Workflow

## Spec-first development

Every feature starts with a spec, not with code.

```
1. Write spec  →  2. Review spec  →  3. Create issues  →  4. Implement
```

1. **Write spec** in [`docs/specs/<feature-name>.md`](https://github.com/guilherme-andrade/polyglot-ai/tree/main/docs/specs)
   following the OpenSpec template
2. **Team reviews** the spec — is the scope right? Are the API contracts clear?
   Do all touched contexts know what they need to provide?
3. **Create issues** from the spec, one per bounded context when possible
4. **Implement** — AI agents and humans work on their issues independently
   because the contracts are defined upfront

### When a spec is required

| Change | Spec? |
|--------|-------|
| New feature touching API or data model | **Required** |
| Feature touching multiple bounded contexts | **Required** |
| Bug fix (no API/data model change) | No — detailed issue body |
| Refactor within a single context | No — issue + ADR if needed |
| Docs, tooling, CI | No |

## Branching

All work happens on branches off `main`:

```
main          ← protected, requires PR + 1 approval
├── feature/*  ← new features
├── fix/*      ← bug fixes
└── chore/*    ← tooling, dependencies, maintenance
```

Squash-merge to keep history clean. No long-lived branches besides `main`.

## Pull requests

1. Keep PRs scoped to **one bounded context** where possible
2. Link the spec in the PR description
3. CI must pass (format, lint, archunit, tests)
4. At least **one human review** required. AI reviews encouraged as a first pass.

## AI agent rules

These are in [`CLAUDE.md`](https://github.com/guilherme-andrade/polyglot-ai/blob/main/CLAUDE.md)
and apply to every task:

1. **Read the spec first** — if no spec exists, one must be written and agreed upon
2. **Read the subdirectory README** before working in that part of the codebase
3. **Check `docs/architecture.md`** for DDD conventions before writing server code

AI agents should not cross bounded context boundaries in a single PR unless there
is an explicit cross-context contract defined in the spec.

## Quality gates

All CI pipelines must pass before merge:

| Gate | Server | App |
|------|--------|-----|
| Formatting | Spotless | Prettier |
| Linting | Checkstyle | ESLint |
| Type checking | Java compilation | `tsc --noEmit` |
| DDD boundaries | ArchUnit | N/A |
| Tests | JUnit 5 + Testcontainers | Jest + RNTL |

## Pre-commit hooks

Lefthook runs on every commit:
- Formatting (Spotless / Prettier)
- Linting (Checkstyle / ESLint)
- ArchUnit tests (server)

Failing hooks block the commit. Fix the issue and try again.

## Getting started

First-time setup:

```bash
./scripts/setup.sh            # Install all dependencies
./scripts/verify.sh           # Verify everything is ready
```

Daily development:

```bash
# Server
cd server
docker compose up -d          # PostgreSQL + MongoDB
./gradlew bootRun             # Spring Boot on :8080

# App
cd app
pnpm install
pnpm start                    # Expo dev server
```

See the repo [CLAUDE.md](https://github.com/guilherme-andrade/polyglot-ai/blob/main/CLAUDE.md)
for the full project reference.

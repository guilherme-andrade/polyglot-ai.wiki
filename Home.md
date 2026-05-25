# Polyglot AI

A gamified language-learning mobile app that builds daily lessons from content you love.
React Native (Expo) + Spring Boot 3.5. Monorepo, 3-person team, heavy AI collaboration.

## Quick links

- [Architecture](Architecture) — DDD, bounded contexts, project structure
- [Deployments](Deployments) — Environments, pipelines, triggers
- [Development Workflow](Development-Workflow) — Spec-first, branching, AI agents, PRs
- [Setup script](https://github.com/guilherme-andrade/polyglot-ai/blob/main/scripts/setup.sh) — one-command dev environment setup

## Reference (in repo)

- [CLAUDE.md](https://github.com/guilherme-andrade/polyglot-ai/blob/main/CLAUDE.md) — project router for AI agents
- [Project Manifesto](https://github.com/guilherme-andrade/polyglot-ai/blob/main/docs/project-manifesto.md) — vision, tech stack, team workflow
- [ADR index](https://github.com/guilherme-andrade/polyglot-ai/blob/main/docs/README.md) — all Architecture Decision Records
- [Specs](https://github.com/guilherme-andrade/polyglot-ai/tree/main/docs/specs) — OpenSpec feature specifications

## Stack at a glance

| Layer | Technology |
|-------|-----------|
| Mobile | React Native (Expo SDK 52+) + TypeScript |
| Backend | Java 21 LTS + Spring Boot 3.5 |
| Primary DB | PostgreSQL 17 + pgvector |
| Secondary DB | MongoDB 8 |
| API | REST |
| Infra | Terraform + Ansible + GitHub Actions |

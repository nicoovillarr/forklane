# Forklane

Forklane is a self-hosted remote debugging workspace manager.

Its goal is simple: allow developers to quickly recreate, launch, and debug development environments remotely without relying on heavyweight deployment platforms or CI/CD pipelines.

Forklane can:
- clone Git repositories
- checkout branches or commits
- manage multiple isolated workspace instances
- launch projects using configurable runtime commands
- expose applications through a reverse proxy
- stream logs in real time through a web UI

The project is designed primarily for:
- remote debugging
- reproducible development environments
- self-hosted workflows
- fast temporary runtime sessions

Forklane is **not** intended to be:
- a production deployment platform
- a Kubernetes replacement
- a CI/CD system
- a multi-tenant PaaS

## Current Status

Forklane is currently in early MVP development.

The initial focus is:
- repository management
- runtime process orchestration
- realtime logs
- remote debugging workflows

## Planned Stack
- Next.js
- NestJS
- Docker
- Caddy
- SQLite

## License

Forklane is licensed under the GNU AGPL v3.0 license.

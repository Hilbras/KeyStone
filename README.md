# Keystone

**A self-hosted, modern identity platform.** OIDC / OAuth 2.1, passkeys-first,
multi-tenant, encrypted by default, and connectable from any stack in minutes.

> **Status: design phase.** No runtime code yet. The recurring source of truth is
> [`docs/BLUEPRINT.md`](docs/BLUEPRINT.md); decisions are recorded in its §21 log.

---

## Why

Existing options force a trade-off: SaaS identity (Auth0, Okta, Clerk) means your
data lives elsewhere and bills scale with users; self-hosted Keycloak is powerful
but heavy, Java-based and painful to integrate.

Keystone takes the third path:

- **Own the code** — no fork, no framework, no vendor runtime.
- **Own the data** — Postgres you control, with per-tenant envelope encryption.
- **Own the integration** — protocol-first OIDC, so *any* language, framework or
  device connects without waiting for an SDK.

## Stack at a glance

| Layer | Choice |
| --- | --- |
| Core | Go (latest stable), single static binary |
| Protocols | Our own OIDC / OAuth 2.1 implementation on `go-jose`, `go-webauthn` |
| Data | PostgreSQL + Row-Level Security, `pgx` + `sqlc` (no ORM) |
| Crypto | Argon2id, Ed25519/ES256, AES-256-GCM, envelope KEK→DEK per tenant |
| Login UI | Server-rendered `html/template` + HTMX, zero third-party JS |
| Docs site | Astro (static, SEO-first) |
| SDKs | TypeScript suite (`@hilbras/keystone-*`), mobile, OpenAPI-generated others |
| Deploy | Docker Compose (VPS) and Helm (Kubernetes), first-class equally |

## Read next

- [`docs/BLUEPRINT.md`](docs/BLUEPRINT.md) — architecture, data model, crypto spec, threat model, decision log
- [`docs/PLAN.md`](docs/PLAN.md) — implementation plan: workstreams, task-level breakdown, gates, critical path, migration

## License

[Apache-2.0](LICENSE). Commercial/enterprise editions may be added later; the core stays open.

# Keystone — Implementation Plan

**Version:** 1.0 · **Date:** 2026-11-29 · **Companion to:** [`BLUEPRINT.md`](BLUEPRINT.md)
**Horizon:** 34 weeks (17 two-week sprints) to GA · **Effort:** ≈470 person-days ≈ 94 person-weeks

> This plan is executable: every task has an ID, an estimate in person-days (`d`), explicit
> dependencies and binary acceptance criteria. A task is the size of **one pull request**.
> Architecture is *not* re-decided here — see `BLUEPRINT.md` §21 (D1–D14).

---

## 1. How to use this plan

| Rule | Meaning |
| --- | --- |
| One task = one PR | If a task needs more than ~400 changed lines, split it and add `a`/`b` suffixes. |
| AC is binary | "Done" means every acceptance criterion is demonstrable, not "mostly works". |
| Gates are hard | No phase starts before the previous gate signs off. Slip = cut scope, not quality. |
| Deviations need an ADR | Any change to a blueprint decision gets `docs/adr/NNNN-*.md` before code. |
| Plan is versioned | Scope changes land as a diff to this file, reviewed like code. |

**Definition of Ready** (a task may start only when): acceptance criteria written · dependencies merged · needed ADR accepted · no open question blocking it.

**Global Definition of Done** (every task):

1. Reviewed by one other engineer (security-sensitive changes: two).
2. Unit tests + integration test where state is involved; ≥90% coverage on crypto/oidc/session/tenancy packages.
3. Observability: metric or span added for any new code path that can fail.
4. Docs touched: package doc comment, OpenAPI entry, or runbook as applicable.
5. `golangci-lint`, `gosec`, `govulncheck` clean; no new dependency without a justification paragraph in the PR.
6. Audit event emitted for any security-relevant action.
7. Migration present and forward-only; restore path verified in CI.

---

## 2. Delivery model

```
Sprint:    S1    S2  S3  S4      S5  S6  S7      S8  S9  S10 S11    S12 … S17
Phase:    [P0]──────[P1]──────────[P2]────────────[P3]─────────────[P4]──────────▶ GA
Week:      1-2     3–8           9–14           15–22             23–34
Gate:      G1      G2            G3             G4                G5
```

- **Cadence:** 2-week sprints, weekly 30-min demo, gate review at each `Gx`.
- **Branching:** trunk-based; short-lived branches (<3 days); risky paths behind feature flags.
- **Releases:** server minor monthly from P2 onward (0.x during development, 1.0 at G5); patches on demand; SDKs version independently via `changesets`.

### Gates

| Gate | When | Sign-off requires |
| --- | --- | --- |
| **G0** | now | This plan approved; P0 scope accepted |
| **G1** | end S1 | `docker compose up` → `/healthz` 200; CI green; repo hygiene complete |
| **G2** | end S4 | Passkey login via code+PKCE from a real client; refresh rotation; audit chain; OIDC conformance *basic* subset green |
| **G3** | end S7 | Two tenants provably isolated; zero-downtime key rotation; admin API + console; audit export |
| **G4** | end S11 | Conformance **basic + config + RP-logout** green; TS/Next/SPA/CLI/mobile demos authenticating; DPoP working |
| **G5** | end S17 | External pen test clean (no open critical/high); signed GA artifacts; 3 pilot tenants; docs live |

### Workstreams

| ID | Workstream | Owns |
| --- | --- | --- |
| W1 | Protocol | OIDC/OAuth endpoints, conformance, token semantics |
| W2 | Identity & crypto | passkeys, TOTP, passwords, sessions, keys, envelope encryption |
| W3 | Data & tenancy | schema, RLS, migrations, quotas, isolation tests |
| W4 | API & admin | management API, OpenAPI, console, audit, webhooks |
| W5 | Clients & SDKs | TS suite, CLI, mobile, device flow, generated SDKs |
| W6 | UI/UX & docs | login UI, consent, portal, Astro docs, quickstarts |
| W7 | Platform | CI/CD, images, Helm, Compose, observability, release |
| W8 | Security | threat model, audits, pen test, disclosure, response |

---

## 3. Team assumptions

| Role | FTE | Responsibility |
| --- | --- | --- |
| Core engineer (Go, protocols) | 1.0 | W1, W2 |
| Backend engineer (Go, data) | 1.0 | W3, W4 |
| Client engineer (TS/UI) | 0.8 | W5, W6 |
| Platform/DevOps | 0.3 | W7 |
| Security reviewer (external) | 0.1 | W8, gate reviews, crypto review |
| Design | 0.2 | login/portal UX |

≈2.5–3.0 FTE. At 1 FTE the same plan is ~20 months — the honest arithmetic, stated so scope is a choice.

**Decision authority:** product owner (you) approves gates, scope changes and the open questions in `BLUEPRINT.md` §20.

---

## 4. Phase 0 — Foundation (weeks 1–2, ~16 d)

| ID | Task | d | Depends | Acceptance criteria |
| --- | --- | --- | --- | --- |
| P0-01 | Monorepo skeleton + `go.mod` (`github.com/hilbras/keystone`), `.golangci.yml`, `Makefile` | 1 | — | `go build ./...` clean; `make lint test` works |
| P0-02 | Config system (`koanf`): env + file, typed struct, fail-fast validation | 2 | P0-01 | Missing/invalid config exits non-zero with a precise message; `KEYSTONE_*` documented in `.env.example` |
| P0-03 | Structured logging (`slog`) + redaction middleware | 2 | P0-02 | Tokens/cookies/emails/IPs never appear in logs (test asserts); JSON output; level configurable |
| P0-04 | HTTP server + middleware chain (chi): request ID, panic recovery, timeouts, body limits, security headers | 2 | P0-03 | Every response carries `X-Request-Id`; oversized bodies rejected; headers verified by test |
| P0-05 | `/healthz`, `/readyz`, `/version` (ldflags build info) | 1 | P0-04 | readyz checks DB; version matches git tag |
| P0-06 | Dockerfile (distroless, multi-stage) + `deploy/docker/compose.yaml` with Postgres | 2 | P0-05 | Image < 30 MB; `docker compose up` serves `/healthz`; non-root, read-only FS |
| P0-07 | Migration harness (`goose` embedded) + `keystone migrate up/down/status` | 2 | P0-01 | Advisory lock prevents concurrent runs; first migration applied in compose smoke test |
| P0-08 | Test harness: testify, testcontainers, coverage gates | 2 | P0-07 | Integration test spins real Postgres; coverage gate fails below threshold |
| P0-09 | CI: lint, unit, integration, build, image scan; branch protection | 1 | P0-08 | Red CI blocks merge; artifacts uploaded |
| P0-10 | ADR folder + template + ADR-0001…0003 (stack, no-fork, RLS) | 1 | — | ADR template enforced by review checklist |
| P0-11 | `SECURITY.md`, `CONTRIBUTING.md`, issue/PR templates, `.editorconfig` | 1 | — | SECURITY.md states disclosure address + 90-day policy |
| P0-12 | Threat model v0 draft (`docs/threat-model.md`) | 1 | — | STRIDE table with trust boundaries and data flows per component |

**G1 exit:** compose smoke test green in CI; no secrets in repo (secret scanning on).

---

## 5. Phase 1 — Identity core, single tenant (weeks 3–8, ~109 d)

### Epic 1.1 — Crypto foundation (W2)

| ID | Task | d | Depends | Acceptance criteria |
| --- | --- | --- | --- | --- |
| P1-101 | `KeyProvider` interface + `age` implementation (dev/VPS) | 3 | P0-02 | Wrap/unwrap round-trip; wrong-key fails closed; interface has exactly 4 methods |
| P1-102 | `KeyProvider` Vault Transit implementation | 3 | P1-101 | Token renewal handled; timeout+retry with backoff; errors mapped, no key material logged |
| P1-103 | Envelope encryption: per-tenant DEK, versioned keys, AAD binding | 4 | P1-101 | Ciphertext carries `kid`; AAD mismatch fails; rotation of DEK re-wraps without data rewrite |
| P1-104 | Blind index helper (HMAC-SHA256 + pepper, versioned) | 2 | P1-103 | Same input same index; pepper version upgrade path tested |
| P1-105 | Fuzz + property tests for crypto package | 2 | P1-103 | 10 min fuzz clean; no panics; reorder/truncation attacks rejected |

### Epic 1.2 — Users & credentials (W2)

| ID | Task | d | Depends | Acceptance criteria |
| --- | --- | --- | --- | --- |
| P1-201 | Schema: `users`, `credentials_passkey`, `credentials_totp`, `credentials_password`, `recovery_codes` | 3 | P1-104 | Migrations forward-only; unique `(tenant_id, email_hash)`; encrypted columns typed `bytea` |
| P1-202 | Registration flow (email → verify → passkey enrol) | 5 | P1-201 | Verification token single-use, 15 min; enumeration-safe responses; audit events |
| P1-203 | Passkey registration via `go-webauthn` | 4 | P1-202 | Discoverable credentials; attestation policy configurable; duplicate credential rejected |
| P1-204 | Passkey authentication (assertion) | 4 | P1-203 | Sign-counter regression detected; backup-eligible flags stored; user handle not leaked |
| P1-205 | TOTP enrol/verify + recovery codes | 4 | P1-202 | ±1 step tolerance; replay of used step rejected; codes single-use, hashed |
| P1-206 | Argon2id password credential (optional per tenant) | 3 | P1-202 | Params m=64MiB/t=3/p=4; pepper versioned; dummy-hash path equalizes timing |

### Epic 1.3 — Sessions (W2)

| ID | Task | d | Depends | Acceptance criteria |
| --- | --- | --- | --- | --- |
| P1-301 | Sealed cookie format v1 (`v1.kid.nonce.ct`), HKDF session keys | 3 | P1-103 | Tamper detection; two key generations valid; `__Host-` prefix enforced |
| P1-302 | Session store: idle/absolute expiry, AAL/AMR, revocation | 4 | P1-301 | Revocation takes effect on next request; expiry boundaries tested |
| P1-303 | CSRF double-submit + `Origin`/`Sec-Fetch-Site` enforcement | 2 | P1-302 | Cross-origin POST rejected; form token bound to session |

### Epic 1.4 — OIDC core (W1)

| ID | Task | d | Depends | Acceptance criteria |
| --- | --- | --- | --- | --- |
| P1-401 | Signing key bootstrap + JWKS endpoint + rotation skeleton | 4 | P1-103 | `kid` stable per key; private key never serialized unencrypted; JWKS valid per RFC 7517 |
| P1-402 | Discovery document (`/.well-known/openid-configuration`) | 2 | P1-401 | All required fields; no unsupported capabilities advertised |
| P1-403 | `/authorize`: code flow, PKCE S256 required, state/nonce | 6 | P1-302 | Missing PKCE → `invalid_request`; exact redirect match; request logged with no token material |
| P1-404 | Consent screen + grant persistence | 4 | P1-403 | Explicit scope display; deny path returns `access_denied`; grant stored |
| P1-405 | `/token`: code exchange, single-use codes, client auth | 6 | P1-403 | Code replay → family revoke; public clients PKCE-only; confidential clients secret or `private_key_jwt` |
| P1-406 | Access token minting (ES256, `at+jwt`) + ID token | 4 | P1-405 | Claims per blueprint §8.1/8.2; `aud`/`azp` correct; 15 min default |
| P1-407 | `/userinfo` with scope gating | 3 | P1-406 | Only consented claims returned; `invalid_token` on bad signature |
| P1-408 | Login UI: email, passkey (conditional UI), TOTP, recovery, consent, error pages | 8 | P1-204, P1-404 | Zero third-party requests (test asserts CSP + no external URLs); a11y pass; `noindex` |
| P1-409 | OIDC error → human message mapper | 2 | P1-408 | Every spec error code has a page with next action; no stack traces |

### Epic 1.5 — Refresh, audit, limits (W1/W8)

| ID | Task | d | Depends | Acceptance criteria |
| --- | --- | --- | --- | --- |
| P1-501 | Refresh tokens: opaque, hashed, rotate, reuse detection, family revoke | 5 | P1-405 | Reuse revokes family + audit event; idle/absolute lifetimes enforced |
| P1-502 | Audit chain: append-only table, `prev_hash`/`entry_hash`, verify CLI | 4 | P1-201 | Tamper breaks verification; app role has no UPDATE/DELETE |
| P1-503 | Rate limiting: login/token/registration token buckets | 4 | P0-07 | Per-IP and per-account limits; `429` includes `Retry-After`; bypass impossible via headers |
| P1-504 | E2E harness app (SPA + CLI) for protocol tests | 5 | P1-408 | Full login → token → userinfo → refresh in CI |
| P1-505 | Conformance suite harness (Docker) + fix basic-subset gaps | 8 | P1-504 | Basic subset green; failures triaged with owners |

**G2 exit:** real client authenticates with a passkey; refresh rotation proven; audit verified; conformance basic green.

---

## 6. Phase 2 — Tenancy, admin, keys (weeks 9–14, ~108 d)

### Epic 2.1 — Multi-tenancy (W3)

| ID | Task | d | Depends | Acceptance criteria |
| --- | --- | --- | --- | --- |
| P2-101 | `tenants` schema + path-based issuer `/t/{slug}` routing | 3 | P1-402 | Slug immutable; reserved slugs blocked; issuer stable in discovery |
| P2-102 | Tenant auth policy + quota fields | 2 | P2-101 | Passkey-only tenants supported; quota defaults applied |
| P2-103 | RLS on all tenant tables (`ENABLE`+`FORCE`), app-role separation | 5 | P2-101 | Every table verified by catalog test; `keystone.tenant_id` unset → 0 rows |
| P2-104 | `WithTenant` transaction binding; forbid raw pool use in handlers (lint rule) | 3 | P2-103 | Lint fails on `pool.Query` in `internal/api`; round-trip tested |
| P2-105 | Cross-tenant test suite: every endpoint, tenant A → B | 6 | P2-104 | Any 200/leak fails build; runs on every PR |
| P2-106 | Per-tenant DEK provisioning + rotation job | 4 | P2-103 | Rotation re-encrypts in batches; progress metric; resumable |

### Epic 2.2 — Clients & management API (W4)

| ID | Task | d | Depends | Acceptance criteria |
| --- | --- | --- | --- | --- |
| P2-201 | `clients` schema + secret hashing + redirect URI validation | 4 | P2-103 | https-only (localhost exempt); no wildcards/fragments; secret shown once |
| P2-202 | OpenAPI 3.1 spec (source of truth) + `oapi-codegen` handlers | 6 | P2-201 | Spec linted; handler signatures generated; drift check in CI |
| P2-203 | Management API auth: API keys (prefix+hash, scopes, expiry) | 3 | P2-202 | Revoked key fails immediately; scopes enforced per endpoint |
| P2-204 | Users/credentials/sessions endpoints (CRUD, revoke, list) | 5 | P2-203 | Pagination, filtering, tenant scoping; `problem+json` errors |
| P2-205 | Idempotency keys on mutating endpoints | 2 | P2-204 | Replay returns original response; conflict on body change |
| P2-206 | Usage/quota endpoints + enforcement middleware | 3 | P2-204 | Exceeding quota → `402`/`429` per policy; counters accurate ±1 |

### Epic 2.3 — Admin console (W6)

| ID | Task | d | Depends | Acceptance criteria |
| --- | --- | --- | --- | --- |
| P2-301 | Console shell: tenant switcher, nav, auth via platform staff keys | 3 | P2-203 | Staff auth separate from tenant users; session short-lived |
| P2-302 | User search/inspect + session revoke | 4 | P2-204 | Search by email blind index; revoke confirmed and audited |
| P2-303 | Client config UI + secret rotation | 3 | P2-201 | Secret rotation invalidates old secret after grace flag |
| P2-304 | Audit viewer + export (JSONL) | 3 | P1-502 | Filter by action/actor/time; export signed |
| P2-305 | Key rotation UI with dry-run | 2 | P1-401 | Dry-run lists affected `kid`s; real run audited |

### Epic 2.4 — Onboarding, webhooks, email (W4)

| ID | Task | d | Depends | Acceptance criteria |
| --- | --- | --- | --- | --- |
| P2-401 | Invitations + tenant roles (owner/admin/member) | 4 | P2-204 | Invite single-use, expiry; role matrix enforced server-side |
| P2-402 | Webhooks: HMAC-signed delivery, retries/backoff, delivery log | 5 | P2-204 | SSRF guard (private/link-local/metadata deny, no redirects); replay-resistant timestamp |
| P2-403 | SMTP config + templates + DKIM + verification/magic-link flows | 5 | P2-401 | Magic link 15 min single-use; bounce handling; templates i18n-ready |
| P2-404 | Signing key rotation job with overlap windows | 3 | P1-401 | Old keys stay published ≥180 d; zero-downtime verified by test |

**G3 exit:** isolation suite green on all endpoints; rotation proven zero-downtime; admin can run a tenant end-to-end; audit export verifiable.

---

## 7. Phase 3 — SDKs & sender-constrained tokens (weeks 15–22, ~116 d)

### Epic 3.1 — TypeScript core (W5)

| ID | Task | d | Depends | Acceptance criteria |
| --- | --- | --- | --- | --- |
| P3-101 | `@hilbras/keystone-core`: discovery cache, PKCE, code exchange, logout | 5 | P2-202 | Works against live server in CI; no runtime deps beyond `jose` |
| P3-102 | JWT/ID-token verification (JWKS cache, alg allowlist, clock skew) | 3 | P3-101 | Rejects `none`/unexpected alg; handles rotation via `kid` miss refetch |
| P3-103 | Cookie/session helpers (sealed cookie crypto for BFF) | 3 | P3-101 | AES-GCM, key rotation aware; tamper test |
| P3-104 | Typed errors + `problem+json` parsing | 1 | P3-101 | Every server error maps to a typed SDK error |

### Epic 3.2 — Framework adapters (W5)

| ID | Task | d | Depends | Acceptance criteria |
| --- | --- | --- | --- | --- |
| P3-201 | Next.js adapter (App Router, middleware, BFF, server actions) | 6 | P3-103 | Tokens never sent to browser (test asserts); example app deployed in CI |
| P3-202 | React SPA adapter (provider, hooks, in-memory tokens) | 4 | P3-101 | No `localStorage` usage (lint rule); silent refresh via cookie |
| P3-203 | Express + Fastify adapters | 5 | P3-101 | Middleware/plugin parity; tests per adapter |
| P3-204 | Hono + Vue + Nuxt adapters | 5 | P3-101 | Same contract tests pass across all adapters |
| P3-205 | `create-keystone-app` / `npx @hilbras/keystone-cli init` | 4 | P3-203 | Detects framework, writes config, prints next steps; idempotent |

### Epic 3.3 — CLI, device flow, DPoP (W1/W5)

| ID | Task | d | Depends | Acceptance criteria |
| --- | --- | --- | --- | --- |
| P3-301 | Device authorization flow (`/device_authorization`, user-code UI, polling) | 5 | P1-405 | `authorization_pending`/`slow_down` respected; codes expire; rate limited |
| P3-302 | CLI commands: `login`, `token`, `whoami`, `logout` | 3 | P3-301 | Tokens in OS keychain; no plaintext on disk |
| P3-303 | DPoP: proof validation, `jti` replay cache, `cnf` binding | 5 | P1-406 | Wrong `htu`/`htm` rejected; replay within 300 s rejected; per-client toggle |
| P3-304 | `introspect` + `revoke` endpoints (RFC 7662/7009) | 3 | P1-501 | Revoke cascades to refresh family; introspection auth required |

### Epic 3.4 — Mobile (W5)

| ID | Task | d | Depends | Acceptance criteria |
| --- | --- | --- | --- | --- |
| P3-401 | Swift SDK: ASWebAuthenticationSession + passkeys + Keychain | 8 | P1-408 | Demo app signs in and refreshes; no tokens in UserDefaults |
| P3-402 | Kotlin SDK: Custom Tabs + Credential Manager + Keystore | 8 | P1-408 | Same flows on API 28+; instrumented test on emulator |
| P3-403 | Mobile docs + sample repos | 4 | P3-401, P3-402 | Copy-paste quickstart verified on device |

### Epic 3.5 — Conformance & docs v1 (W1/W6)

| ID | Task | d | Depends | Acceptance criteria |
| --- | --- | --- | --- | --- |
| P3-501 | Full conformance: basic, config, RP-initiated logout | 8 | P3-101 | Green in CI; waiver list empty or ADR-documented |
| P3-502 | Quickstarts per framework + API reference skeleton | 6 | P3-201 | Every quickstart executed in CI against a live server |
| P3-503 | SDK release pipeline (changesets, Trusted Publishing, provenance) | 4 | P3-205 | `0.x` pre-release published with SLSA provenance; `publint`/`attw` clean |

**G4 exit:** conformance green; 2 web demos + CLI + iOS/Android authenticate end-to-end; SDK pre-release published.

---

## 8. Phase 4 — Product, federation, GA (weeks 23–34, ~123 d)

### Epic 4.1 — Developer portal (W6)

| ID | Task | d | Depends | Acceptance criteria |
| --- | --- | --- | --- | --- |
| P4-101 | Astro site shell: landing, docs, API reference from OpenAPI, search (Pagefind) | 8 | P3-502 | Lighthouse ≥95 SEO/perf; sitemap, structured data, OG images |
| P4-102 | Self-service: signup, tenant creation, client creation, API keys | 6 | P2-204 | Full flow without staff intervention; abuse controls |
| P4-103 | Usage dashboard + quota display + plan limits | 4 | P2-206 | Numbers match API; no client-side trust |

### Epic 4.2 — Generated SDKs (W5)

| ID | Task | d | Depends | Acceptance criteria |
| --- | --- | --- | --- | --- |
| P4-201 | Generate Go/Python/.NET/Java clients from OpenAPI; smoke tests | 8 | P2-202 | Each generated SDK passes create-user/list-clients flow |
| P4-202 | Publish pipeline (PyPI/NuGet/Maven/Go proxy) | 4 | P4-201 | Signed/provenance where supported; versioned with OpenAPI |

### Epic 4.3 — Federation (W1/W2)

| ID | Task | d | Depends | Acceptance criteria |
| --- | --- | --- | --- | --- |
| P4-301 | Generic OIDC federation (`users_identities`) + presets for Google/GitHub/Microsoft | 8 | P2-401 | Presets are config over one adapter (no special-case code); account linking rules explicit |
| P4-302 | SAML 2.0 SP: metadata, ACS, assertion validation, IdP config UI | 12 | P4-301 | XML hardening (no DTD/XXE), signature verified, clock skew, replay cache; fuzz clean |
| P4-303 | SCIM 2.0: Users/Groups, filter, pagination, provisioning hooks | 8 | P4-301 | RFC 7643/7644 conformance subset; deprovision revokes sessions |

### Epic 4.4 — Orgs, compliance, hardening (W2/W4/W8)

| ID | Task | d | Depends | Acceptance criteria |
| --- | --- | --- | --- | --- |
| P4-401 | Organizations + memberships + org-scoped SSO | 6 | P4-301 | Roles enforced; org switch doesn't cross tenant |
| P4-402 | GDPR: export (JSON) + delete (cascading, audited) | 4 | P2-204 | Delete removes PII ciphertext; audit retained per policy |
| P4-403 | External pen test + remediation | 10 | P4-302 | No open critical/high; medium accepted with ADR |
| P4-404 | Chaos + load: 10× target traffic, pod kill during rotation, DB failover | 5 | P2-404 | SLOs hold; no token loss; documented results |
| P4-405 | Helm chart GA + compose GA + upgrade/backup/restore runbooks | 6 | P0-06 | Restore drill passes from bare Postgres + KMS backup |

### Epic 4.5 — Launch (all)

| ID | Task | d | Depends | Acceptance criteria |
| --- | --- | --- | --- | --- |
| P4-501 | Security whitepaper + threat model v1 + DPA/subprocessor list | 4 | P4-403 | Reviewed by security reviewer |
| P4-502 | `v1.0.0` release: signed images, SBOM, release notes, migration guide | 3 | P4-405 | `cosign verify` passes; artifacts reproducible |
| P4-503 | 3 pilot tenants onboarded + feedback loop | 6 | P4-102 | Each completes integration in <1 day, tracked |

**G5 exit:** GA artifacts published and signed; pen test clean; pilots live; docs complete.

---

## 9. Critical path

```
crypto keys (P1-101/103) → sessions (P1-301) → OIDC token (P1-405/406)
   → conformance (P1-505) → RLS (P2-103) → management API (P2-202)
   → TS core (P3-101) → adapters (P3-201) → conformance full (P3-501) → GA (P4-502)
```

Any slip on `P1-103`, `P1-405`, `P2-103` or `P3-101` moves GA one-to-one. Those four get the
most senior attention and may not be parallelised away.

---

## 10. Architecture of the work vs. the plan

| Blueprint section | Built by |
| --- | --- |
| §6 tenancy / RLS | P2-101…106 |
| §7 data model | P1-201, P2-101, P2-201, P2-401, P4-401 |
| §8 tokens/sessions | P1-301…303, P1-406, P1-501 |
| §9 crypto | P1-101…105, P2-106, P2-404 |
| §10 endpoints | P1-402…407, P3-301, P3-304, P4-302, P4-303 |
| §11 auth methods | P1-202…206, P4-301, P4-302 |
| §12 developer experience | P3-205, P3-502, P4-101…103 |
| §13 security | P0-12, P1-502/503/505, P2-105, P3-501, P4-403/404 |
| §14 observability | P0-03/04/05, continuous |
| §15 supply chain | P0-09, P3-503, P4-502 |
| §16 testing | P0-08, P1-105/504, P2-105, P4-404 |
| §17 phases | this document |

---

## 11. Environments

| Env | Purpose | Data | Access |
| --- | --- | --- | --- |
| **local** | development | seeded dev tenant, ephemeral Postgres | developer |
| **CI** | ephemeral per PR | throwaway containers | automation |
| **staging** | integration + load + demos | synthetic only, real KMS sandbox | team |
| **prod** | pilots → GA | real | least privilege, break-glass audited |

Rules: no prod data in staging · all secrets from KMS/secret store (never env plaintext in prod) · migrations run as a gated job, never from app start in prod.

---

## 12. Quality gates matrix

| Gate | Blocks | Threshold |
| --- | --- | --- |
| `golangci-lint` | merge | 0 issues |
| `gosec` | merge | 0 medium+ |
| `govulncheck` | merge + release | 0 reachable |
| Unit + integration | merge | pass; coverage ≥90% core |
| Cross-tenant suite | merge (from P2) | 0 leaks |
| Conformance | release (from P3) | basic+config+logout green |
| Fuzz smoke (5 min) | merge | 0 crashes |
| Trivy image scan | release | 0 high/critical |
| ZAP DAST | release | 0 high |
| Pen test | GA | 0 open critical/high |

---

## 13. Security program

| Item | Frequency | Owner |
| --- | --- | --- |
| Threat model refresh | each gate | W8 |
| Crypto design review | on any `internal/crypto`, `internal/oidc` change | external reviewer |
| Dependency review | every new dep + monthly Renovate | core |
| Secret scanning + push protection | continuous | platform |
| Fuzzing | CI smoke + nightly 1 h | core |
| DAST | pre-release | platform |
| External pen test | before GA, then annually | external |
| Disclosure policy | published at GA; 90-day coordinated | owner |
| CVE response SLA | critical 7 d, high 30 d, medium 90 d | owner |

---

## 14. Release & versioning

| Artifact | Versioning | Cadence | Signing |
| --- | --- | --- | --- |
| Server binary/image | semver | monthly minor, patches as needed | cosign + SLSA provenance |
| Management API | `/v1`, additive-only | with server | — |
| TS SDKs | independent semver via changesets | per change | npm provenance |
| Mobile SDKs | independent semver | per change | SPM/Maven signing |
| Helm chart | semver, tracks server | monthly | chart signing |

Backward compatibility: API additive-only within `/v1`; deprecations announced two minors ahead with `Sunset` headers; OIDC behaviour changes require an ADR.

---

## 15. Adoption & migration plan

Because the six reference repos are already in use elsewhere, adoption is a designed path, not an afterthought:

| Source | Path to Keystone | Effort | Notes |
| --- | --- | --- | --- |
| **Any OIDC app** (including Auth0/Okta/Clerk front-ends) | change issuer URL + client credentials | hours | protocol-first; no SDK required |
| **Next.js (nextjs-auth0)** | swap adapter to `@hilbras/keystone-next`; same BFF pattern | ~1 day | cookie-session semantics preserved |
| **Express/Fastify/Hono** | adapter swap; middleware name parity | hours | |
| **SPA (okta-auth-js / clerk-js)** | `keystone-core` PKCE; remove vendor SDK | ~1 day | in-memory tokens instead of storage |
| **Mobile** | replace vendor SDK with Keystone mobile SDK | 1–2 days | system-browser flow identical |
| **Keycloak realm** | export users via SCIM/API; **passwords cannot be migrated reliably** | 2–5 days | force passkey enrolment or reset; document explicitly |

Migration mechanics: **shadow mode** (run Keystone in parallel, compare ID-token claims), then canary 5% of users, then cutover with a reversible flag. Bulk import via management API supports users, identities, credentials where portable (passkey public keys **are** portable; password hashes are not — only Argon2id hashes re-hashable with our params).

Explicit non-promise: no password-hash import from Okta/Auth0/Clerk (different KDFs); those users get a passkey-enrolment or reset link. Stated now to avoid a surprise at pilot time.

---

## 16. Risk register

| ID | Risk | L | I | Trigger | Response |
| --- | --- | --- | --- | --- | --- |
| R1 | Scope creep into enterprise features | H | H | any unplanned epic | cut from P4, log as post-GA |
| R2 | OIDC conformance gaps discovered late | M | H | P3-501 red | conformance harness moved into P1 CI (already P1-505) |
| R3 | Crypto/key-management defect | L | C | review finding | audited primitives only; fuzz + review; halt feature work |
| R4 | KMS unavailable in self-host | M | H | readyz failing | 4 providers incl. age; offline key option; documented |
| R5 | SAML/XML attack surface | M | H | fuzz finding | XML hardening defaults; isolate package; delay SAML if needed |
| R6 | Mobile SDK underestimate | H | M | P3-401/402 slip | thin wrappers only; ship iOS first, Android +2 weeks |
| R7 | Solo-maintainer bus factor | M | H | absence | ADRs, runbooks, 90% core coverage, boring deps |
| R8 | Performance regression under load | M | M | P4-404 | load test in CI from P2; budgets in blueprint §19 |
| R9 | External pen test finds critical at G5 | M | H | report | reserve 3-week remediation buffer at end of P4 |
| R10 | Tenant data leak | L | C | P2-105 failure | build-blocking suite; RLS + app checks; incident runbook |

---

## 17. Metrics of success

| Category | Metric | Target |
| --- | --- | --- |
| Integration | time from docs to first successful login | < 5 min |
| Integration | lines of code for a Next.js app to add auth | < 20 |
| Quality | conformance suite | 100% basic+config+logout |
| Quality | core package coverage | ≥ 90% |
| Security | open critical/high at GA | 0 |
| Performance | token endpoint p99 | < 50 ms |
| Reliability | availability (pilot → GA) | 99.9% |
| Adoption | pilot tenants live at GA | 3 |
| Developer UX | SDK install → working session without support | ≥ 9/10 pilot rating |

---

## 18. Governance

1. **ADR required** for: any deviation from `BLUEPRINT.md`, new direct dependency, new endpoint family, schema-breaking change, crypto parameter change.
2. **Gate reviews** are written: checklist + evidence links (CI runs, test reports, pen-test PDF).
3. **Change control:** scope changes edit this plan in a PR with a `## Change log` entry.
4. **Weekly:** demo + risk review (`R1–R10` states). **Per phase:** retrospective + gate doc.
5. **Freeze windows:** no schema migrations in the last 5 days of a phase; no dependency bumps during a gate week.

---

## 19. Decision needed from you (blocks nothing yet)

| Ref | Question | Default if silent | Needed by |
| --- | --- | --- | --- |
| Q3 (blueprint) | Social login in P1? | **Resolved by design:** generic OIDC adapter in P3 with Google/GitHub/Microsoft presets — no special-case UI code, so P1 stays passkeys+email | P3 |
| Q1 | Hosted offering or self-host only? | self-host only; portal is for adopters | P4 |
| Q2 | Custom tenant domains | post-GA | P2-101 |
| Q5 | SAML IdP-initiated | SP-initiated only | P4-302 |
| Q6 | Regional data pinning | single region | post-GA |

---

## 20. Change log

| Date | Change |
| --- | --- |
| 2026-11-29 | v1.0 — initial plan derived from BLUEPRINT.md v1.0 |

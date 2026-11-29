# Keystone — Architecture Blueprint

**Version:** 1.0 (design) · **Date:** 2026-11-29 · **Status:** accepted, pre-implementation
**Repository:** `github.com/hilbras/keystone` · **License:** Apache-2.0

---

## 1. Purpose

Keystone is a **self-hosted identity platform**: an OpenID Connect / OAuth 2.1
authorization server with a passkeys-first login experience, real multi-tenancy,
encryption at rest and in transit by default, and an integration surface that any
stack can adopt in minutes.

Primary consumers (all three are first-class, per product decision):

1. **First-party apps** — web, mobile, desktop, CLI, extensions, APIs.
2. **Internal teams** — SSO across company products, central administration.
3. **External developers** — client self-service, API keys, quotas, public SDKs and docs.

### What Keystone is

| Capability | In scope |
| --- | --- |
| OIDC / OAuth 2.1 authorization server | v1 |
| Passkeys (WebAuthn), TOTP, magic link, passwords (fallback) | v1 |
| Multi-tenancy with hard data isolation and per-tenant keys | v1 |
| Management API + admin console | v1 |
| TypeScript SDK suite + framework adapters | v1 |
| Mobile (Swift/Kotlin), device flow (CLI/desktop/TV) | v1 |
| Developer portal, OpenAPI-generated SDKs (Python/.NET/Java) | v1 |
| SAML 2.0 SP federation, SCIM 2.0 provisioning | v1 (late phase) |
| Audit trail, webhooks, SIEM export | v1 |
| Organizations / B2B memberships (schema-ready) | v1.1 |

### What Keystone is **not** (deliberate non-goals)

- **Not** a general authorization/policy engine (no Zanzibar-style relation store in v1).
- **Not** a fork of Keycloak/Zitadel/Ory; no upstream code is vendored.
- **Not** a billing/subscription system (it emits events; it does not invoice).
- **Not** a user-profile CRUD backend (it stores identity attributes, not application data).
- **Not** an enterprise IdP (it is an SP/RP for SAML, not a SAML IdP, in v1).

---

## 2. Principles

| # | Principle | Consequence |
| --- | --- | --- |
| P1 | **Own the logic, borrow the primitives** | All protocol flow logic is ours. Cryptographic primitives come from audited libraries. No framework owns the auth path. |
| P2 | **Protocol-first** | Anything that speaks OIDC connects, with or without an SDK. SDKs are ergonomics, not a requirement. |
| P3 | **Secure by default, not by configuration** | Redirect URIs exact-match, PKCE required, tokens short-lived, cookies sealed, tenants isolated by the database itself. |
| P4 | **Minimal supply chain** | ~16 direct Go dependencies, vendored, every one justified. New dependency = written justification. |
| P5 | **Two deployment shapes, one binary** | `docker compose` on a VPS and Helm on Kubernetes are both supported, not afterthoughts. |
| P6 | **Explicit over magic** | SQL over ORM, `html/template` over client rendering, interfaces over reflection. |
| P7 | **Fail closed** | Every auth decision defaults to deny; errors never leak whether an account exists. |
| P8 | **Observable and reversible** | Every security action is audited; every key, token and session is revocable. |

---

## 3. System architecture

```
                            ┌──────────────────────────────────────────┐
   Browser / SPA ──────────▶│  Login UI (server-rendered, HTMX)        │
   Mobile (system browser) ─▶│  /t/{tenant}/login, /consent, /mfa       │
   CLI / desktop ──────────▶│  /device                                   │
                            └───────────────┬──────────────────────────┘
                                            │ in-process handlers
   Resource servers ◀── JWT ──────────────┐ │
   (any language)                          ▼ ▼
                            ┌──────────────────────────────────────────┐
                            │            keystone (Go binary)          │
                            │                                          │
                            │  internal/oidc     authorize, token,     │
                            │                    jwks, userinfo,       │
                            │                    discovery, revoke,    │
                            │                    introspect, par,      │
                            │                    device                │
                            │  internal/authn    passkeys, totp,       │
                            │                    password, magic link  │
                            │  internal/session  sealed cookies,       │
                            │                    rotation, revocation  │
                            │  internal/tenancy  resolution, isolation │
                            │  internal/crypto   keys, envelope, blind │
                            │                    indexes, DPoP         │
                            │  internal/admin    management API        │
                            │  internal/audit    hash-chained log      │
                            │  internal/hooks    pre/post events       │
                            └───────┬───────────────┬──────────────────┘
                                    │               │
                     ┌──────────────▼───┐   ┌───────▼──────────────┐
                     │  PostgreSQL      │   │  KMS (4 impls)       │
                     │  • RLS isolation │   │  Vault Transit       │
                     │  • encrypted PII │   │  AWS KMS / GCP KMS   │
                     │  • audit chain   │   │  age/SOPS (air-gap)  │
                     └──────────────────┘   └──────────────────────┘
                                    │
                              optional Redis
                        (rate limits, DPoP replay cache)
```

The server is **stateless** with respect to requests: sessions, tokens, keys and
rate limits live in Postgres (or Redis). Any number of replicas can run behind a
load balancer without sticky sessions.

---

## 4. Deployment topologies

### 4.1 VPS / small self-host (primary for individual adopters)

```
docker compose up -d
  ├── keystone        (distroless image, < 30 MB, port 8443/8080)
  ├── postgres:18     (volume, RLS, WAL archiving)
  └── (optional) redis
Caddy/Traefik for automatic TLS 1.3
```

Migrations run via `keystone migrate up` as an init container or one-shot job,
guarded by a Postgres advisory lock so concurrent replicas are safe.

### 4.2 Kubernetes (primary for teams)

Helm chart `deploy/helm/keystone`:

- `Deployment` (2+ replicas), `Service`, `Ingress` (cert-manager), `HPA`, `PDB`
- `NetworkPolicy` default-deny; egress allowlist (KMS, SMTP, webhook targets)
- Secrets via External Secrets Operator or CSI Secrets Store (Vault/AWS/GCP)
- Postgres: external (RDS/Cloud SQL) or CloudNativePG operator
- `ServiceMonitor` for Prometheus; OTel Collector sidecar optional
- Pod security: non-root, read-only root FS, seccomp `RuntimeDefault`, dropped caps

### 4.3 Hybrid (product decision)

The identity/session core is self-hosted; **thin SDKs** embed in each app:

| App type | Pattern | Token location |
| --- | --- | --- |
| Next.js / SSR web | **BFF**: SDK runs server-side, sets sealed cookie session | server-side only; browser never sees tokens |
| SPA (React/Vue) | PKCE, tokens in memory | memory; refresh via rotating cookie token |
| Mobile native | System browser (ASWebAuthenticationSession / Custom Tabs), PKCE | Keychain / Keystore |
| Desktop / CLI / TV | Device authorization flow | OS keychain |
| Service-to-service | Client credentials + DPoP or mTLS | env/secret store |

---

## 5. Repository layout (monorepo)

```
keystone/
├── cmd/keystone/            # main: serve | migrate | keygen | admin | version
├── internal/
│   ├── oidc/                # discovery, authorize, token, jwks, userinfo,
│   │                        # revoke, introspect, par, device
│   ├── authn/               # webauthn, totp, password, magiclink, recovery
│   ├── session/             # sealed cookies, rotation, revocation, CSRF
│   ├── tenancy/             # resolution, per-tenant keys, RLS binding
│   ├── crypto/              # keyprovider iface, envelope, blind index, dpop
│   ├── clients/             # OAuth client registry, validation
│   ├── users/               # identity + credential lifecycle
│   ├── admin/               # management API handlers
│   ├── audit/               # append-only hash chain, SIEM export
│   ├── hooks/               # extensibility events (pre/post token, etc.)
│   ├── webhooks/            # signed delivery, SSRF guard, retries
│   ├── mail/                # SMTP, templates, DKIM
│   ├── ratelimit/           # token bucket (PG or Redis)
│   ├── store/               # sqlc-generated queries + tx helpers
│   ├── ui/                  # templates, static assets (embedded)
│   └── config/              # env/file parsing, validation
├── migrations/              # goose SQL, forward-only in prod
├── api/openapi.yaml         # source of truth for management API
├── sdk/
│   ├── ts/                  # @hilbras/keystone-* workspace
│   ├── swift/
│   └── kotlin/
├── web/
│   ├── login/               # Go templates + HTMX (embedded in binary)
│   ├── admin/               # admin console (HTMX for v1)
│   └── docs/                # Astro site (SEO surface) — separate build
├── deploy/
│   ├── docker/              # Dockerfile (distroless), compose.yaml
│   └── helm/keystone/
├── test/
│   ├── conformance/         # OpenID Foundation suite harness
│   ├── integration/         # testcontainers + real Postgres
│   └── load/                # k6/vegeta scenarios
├── docs/                    # BLUEPRINT.md, ADRs, runbooks, threat model
└── .github/workflows/
```

**Why monorepo:** atomic changes across server, API, SDK and docs; one CI; one
version stream; `changesets` drives SDK releases from the same commit that changed
the API. Chosen over split repos for a small team.

---

## 6. Multi-tenancy model

A **tenant** is the isolation boundary. It is lighter than a Keycloak realm
(no per-realm JVM/theme/plugin loading) but stronger in data terms (RLS + separate
data keys).

| Aspect | Decision |
| --- | --- |
| Issuer | Path-based: `https://{host}/t/{tenant_slug}` — no DNS requirement, discovery-safe |
| Custom domains | Later: `tenant_domains` table, TLS via cert-manager/ACME; issuer stays canonical |
| User scope | A user belongs to exactly **one** tenant in v1 (no cross-tenant linking) |
| Staff access | Separate admin plane; platform staff are not tenant users |
| Isolation | PostgreSQL RLS on every tenant-scoped table **plus** application-level checks |
| Keys | One DEK per tenant; one KEK per deployment; signing keys wrapped by KEK |
| Quotas | Per tenant: users, clients, requests/min, webhook endpoints, audit retention |

### RLS pattern (defense in depth)

```sql
-- every tenant-scoped table
ALTER TABLE users ENABLE ROW LEVEL SECURITY;
ALTER TABLE users FORCE ROW LEVEL SECURITY;

CREATE POLICY tenant_isolation ON users
  USING (tenant_id = current_setting('keystone.tenant_id', true))
  WITH CHECK (tenant_id = current_setting('keystone.tenant_id', true));
```

```go
// internal/store/tx.go — every request binds the tenant before touching data
func (s *Store) WithTenant(ctx context.Context, tenantID string, fn func(pgx.Tx) error) error {
    return s.pool.BeginFunc(ctx, func(tx pgx.Tx) error {
        if _, err := tx.Exec(ctx, "SET LOCAL keystone.tenant_id = $1", tenantID); err != nil {
            return err
        }
        return fn(tx)
    })
}
```

`current_setting(..., true)` returns NULL when unset, so a missing binding yields
**zero rows** rather than all rows — fail closed.

---

## 7. Data model (core tables)

All IDs are ULIDs. All timestamps `timestamptz`. PII is stored as ciphertext plus a
blind index (see §9.4).

| Table | Key columns | Notes |
| --- | --- | --- |
| `tenants` | `id, slug UNIQUE, name, status, plan, dek_version, created_at` | slug is immutable after creation |
| `tenant_domains` | `tenant_id, hostname UNIQUE, verified_at` | custom domains, later |
| `users` | `id, tenant_id, status, email_hash, email_enc, name_enc, locale, created_at, last_login_at` | `email_hash` is a blind index; unique per tenant |
| `users_identities` | `id, tenant_id, user_id, provider, subject, email_at_provider_enc` | social/enterprise federation links |
| `credentials_passkey` | `id, tenant_id, user_id, credential_id UNIQUE, public_key, sign_count, aaguid, transports, backup_eligible, backup_state, created_at, last_used_at` | WebAuthn |
| `credentials_password` | `user_id, argon2_hash, pepper_version, updated_at` | optional fallback |
| `credentials_totp` | `user_id, secret_enc, confirmed_at, last_used_step` | replay prevention |
| `recovery_codes` | `user_id, code_hash, used_at` | 10 single-use codes |
| `sessions` | `id, tenant_id, user_id, aal, amr[], ip_hash, ua_hash, created_at, last_seen_at, expires_at, revoked_at, revocation_reason` | server-side truth |
| `refresh_tokens` | `id, tenant_id, session_id, client_id, token_hash, family_id, parent_id, expires_at, used_at, revoked_at` | rotation + reuse detection |
| `clients` | `id, tenant_id, client_id UNIQUE, secret_hash, type, name, redirect_uris[], post_logout_uris[], grant_types[], scopes[], id_token_alg, require_dpop, created_at` | exact-match URIs |
| `client_scopes` | `client_id, scope, description, claims[]` | per-client scope catalogue |
| `grants` | `id, tenant_id, user_id, client_id, scopes[], created_at, revoked_at` | consent records |
| `signing_keys` | `id, tenant_id NULL, kid UNIQUE, alg, public_jwk, private_enc, status, not_before, not_after` | tenant NULL = platform default |
| `email_tokens` | `id, tenant_id, user_id, purpose, token_hash, expires_at, used_at` | verify / reset / magic link |
| `organizations` | `id, tenant_id, name, slug` | B2B container (v1.1) |
| `memberships` | `organization_id, user_id, roles[]` | B2B roles (v1.1) |
| `api_keys` | `id, tenant_id, name, prefix, secret_hash, scopes[], expires_at, last_used_at` | management API |
| `webhooks` | `id, tenant_id, url, secret_enc, events[], enabled` | signed deliveries |
| `webhook_deliveries` | `id, webhook_id, event, status, attempts, response_code, created_at` | retry ledger |
| `audit_events` | `id, tenant_id, actor, action, target, ip_hash, ua_hash, meta_json, prev_hash, entry_hash, created_at` | hash-chained, append-only |
| `rate_limits` | `bucket_key, tokens, refill_at` | mirror of Redis when present |

### Constraints that matter

- `UNIQUE (tenant_id, email_hash)` — one account per email per tenant, without storing plaintext.
- `CHECK (expires_at > created_at)` on sessions/refresh tokens.
- `redirect_uris` validated at write time (https-only except `http://localhost`, no fragments, no wildcards).
- `audit_events` has `REVOKE UPDATE, DELETE` from the application role; only INSERT.

---

## 8. Token and session design

### 8.1 Access token (JWT)

| Property | Value |
| --- | --- |
| Format | JWS compact, `typ: at+jwt` |
| Algorithm | **ES256 default** (broadest client support); EdDSA opt-in per client |
| Lifetime | 15 min default (5–60 configurable per client) |
| Claims | `iss, sub, aud, exp, iat, nbf, jti, tid, client_id, scope, amr, acr, sid` |
| Signing keys | `signing_keys`, `kid` in header, 90-day rotation, 180-day overlap |
| Revocation | Short TTL + `sid` claim allows resource servers to check session state via introspection |

### 8.2 ID token

Standard OIDC claims (`sub, aud, iss, exp, iat, auth_time, nonce, acr, amr, azp`).
Algorithm negotiated per client (`id_token_signed_response_alg`). No custom claims
unless a tenant installs a signed hook.

### 8.3 Refresh token

- Opaque: 32 random bytes, base64url — never a JWT (no information leak, revocable).
- Stored as `HMAC-SHA256(pepper, token)`; plaintext never persisted or logged.
- **Rotation on every use**; reuse of a rotated token revokes the entire `family_id`
  and raises a `refresh_reuse_detected` audit event.
- Absolute lifetime 30 days; idle lifetime 14 days; per-client overrides.

### 8.4 Session

```
Cookie: __Host-keystone_sid
  = v1.<kid>.<nonce>.<ciphertext>          (AES-256-GCM, HKDF(KEK, "session", kid))
  HttpOnly; Secure; SameSite=Lax; Path=/
  Max-Age = 12h (idle) / 30d (remember me)
```

The cookie carries **only** an opaque session ID and a CSRF token. All authority
(session validity, AAL, revocation) is server-side. Two key generations stay valid
during rotation to avoid mass logout.

CSRF: double-submit token bound to the session + `Origin`/`Sec-Fetch-Site` checks on
every state-changing request.

### 8.5 Step-up and AAL

| AAL | Meaning | Triggered by |
| --- | --- | --- |
| `aal1` | single factor (passkey or password) | normal login |
| `aal2` | passkey + TOTP, or hardware-bound passkey | sensitive scopes, admin actions, policy |

`acr_values` in the authorize request maps to required AAL; the server returns
`acr` in tokens and refuses to downgrade.

### 8.6 DPoP (sender-constrained tokens)

P-256 proof JWT with `htm`, `htu`, `jti`, `ath`; `jti` replay cache for 300 s;
access token carries `cnf.jkt`. Enabled per client.

---

## 9. Cryptography specification

### 9.1 Key hierarchy

```
KEK  (KMS, non-exportable, per deployment)
 ├── wraps → DEK_t1, DEK_t2 …        (per tenant, 32 bytes, AES-GCM-wrapped)
 │              └── encrypts PII, TOTP secrets, webhook secrets, email tokens
 ├── wraps → signing keys            (per tenant or platform, ES256/EdDSA)
 └── derives → session keys          (HKDF-SHA256, versioned `kid`)
```

Signing keys are wrapped by the **KEK directly**, not the tenant DEK, so rotating a
tenant DEK never invalidates issued tokens.

### 9.2 Algorithm selection

| Purpose | Algorithm | Rationale |
| --- | --- | --- |
| JWT signing | ES256 default, EdDSA opt-in | compatibility first; EdDSA for modern clients |
| Session cookie / PII / secrets | AES-256-GCM | stdlib, AEAD, FIPS path available |
| Password KDF | Argon2id, m=64 MiB, t=3, p=4 + server pepper | memory-hard |
| Blind index | HMAC-SHA256(pepper, normalized value) | equality lookup without plaintext |
| Refresh/token hashing | HMAC-SHA256(pepper) | irreversible, fast, peppered |
| Webhook signatures | HMAC-SHA256, timestamped | replay-resistant |
| TLS | 1.3 only, X25519/P-256, HSTS preload | modern only |
| DPoP | ES256 (P-256) | universal support |

### 9.3 Rotation policy

| Material | Rotate | Overlap | Procedure |
| --- | --- | --- | --- |
| Signing keys | 90 days | 180 days published | new `kid` active; old keys `rotating` then `retired` |
| Tenant DEK | yearly or on demand | — | re-encrypt rows in background batch job, versioned columns |
| Session keys | 30 days | 1 previous generation | `kid` inside cookie |
| Pepper | yearly, on incident | dual-read window | `pepper_version` column, re-hash on login |
| API keys | per tenant policy | — | prefix + hash; rotation generates new secret once |

### 9.4 PII at rest (blind index pattern)

```
email_enc  = AES-256-GCM(DEK_tenant, "user:{id}:email", email)
email_hash = HMAC-SHA256(pepper, lower(email))     ← indexed, UNIQUE per tenant
```

Login lookup uses `email_hash`; plaintext is decrypted only when rendering that
user's own settings. Database dumps alone cannot enumerate users or reveal addresses.

---

## 10. Protocols and endpoints

### 10.1 OIDC / OAuth 2.1 (per tenant, under `/t/{slug}`)

| Endpoint | Notes |
| --- | --- |
| `/.well-known/openid-configuration` | also `/.well-known/oauth-authorization-server` |
| `/oauth/authorize` | code flow + PKCE **required**; PAR supported |
| `/oauth/par` | pushed authorization request (RFC 9126) |
| `/oauth/token` | code, refresh, client_credentials, device_code, token-exchange (v1.1) |
| `/oauth/jwks.json` | per-tenant public keys |
| `/oauth/userinfo` | scope-gated claims |
| `/oauth/introspect` | RFC 7662, for opaque/refresh tokens |
| `/oauth/revoke` | RFC 7009 |
| `/oauth/device_authorization` | RFC 8628 |
| `/oauth/end_session` | RP-initiated logout (OIDC) |
| `/scim/v2/*` | SCIM 2.0 Users/Groups (phase 4) |
| `/saml/metadata`, `/saml/acs` | SAML SP (phase 4) |

**Explicitly unsupported:** implicit flow, password grant, hybrid flow, request
URIs, wildcard redirects, `none` algorithm. These are removed in OAuth 2.1 and are
attack surface we refuse to carry.

### 10.2 Management API (`/v1`, API-key or client-credentials auth)

`tenants`, `users`, `identities`, `credentials`, `sessions`, `clients`, `grants`,
`keys` (+ `/rotate`), `audit` (read-only), `webhooks`, `organizations`, `invitations`,
`quotas`. OpenAPI 3.1 is the source of truth; handlers are generated/validated
against it, and SDKs are generated from it.

### 10.3 Operator endpoints

`/healthz` (liveness), `/readyz` (DB + KMS reachability), `/metrics` (Prometheus),
`/admin` (console UI), `/docs` (Astro build served separately).

---

## 11. Authentication methods

| Method | Status | Notes |
| --- | --- | --- |
| **Passkeys / WebAuthn** | primary | discoverable credentials, conditional UI, platform + security keys, backup-state tracked |
| **TOTP** | v1 | RFC 6238, ±1 step, replay protection, encrypted secret |
| **Recovery codes** | v1 | 10 single-use, hashed |
| **Email magic link** | v1 | 15 min, single use, bound to tenant, rate limited |
| **Password** | v1 optional per tenant | Argon2id + pepper; can be disabled entirely (passkey-only mode) |
| **Social/enterprise federation** | v1 | Google, GitHub, Microsoft, generic OIDC |
| **SAML IdP federation** | phase 4 | enterprise customers |
| **mTLS** | phase 4 | M2M and high-assurance clients |

Password-less tenants are a supported configuration: `tenant.auth_policy = {password: false, passkeys: true, totp: false}`.

---

## 12. Developer experience ("connect from any project")

This is the product differentiator versus Keycloak, so it gets explicit design:

1. **One issuer URL + one snippet.** `npx @hilbras/keystone-cli init` detects the
   framework and writes the adapter config.
2. **Human-readable errors.** Every OAuth error page explains the fix and links to
   docs — never a bare `invalid_request`.
3. **Copy-paste quickstarts** generated from the same source as the OpenAPI spec, so
   docs cannot drift from reality.
4. **Local-first dev mode.** `keystone dev` runs with SQLite-free Postgres container,
   seeded tenant, `dev@localhost` user, printed credentials.
5. **Zero-config localhost.** `http://localhost:*` redirect handling for development,
   never allowed in production tenants.
6. **SDK version compatibility matrix** published in docs; deprecations announced two
   minor versions ahead.

---

## 13. Security architecture

### 13.1 Threat model (STRIDE, abbreviated)

| Threat | Vector | Control |
| --- | --- | --- |
| Spoofing | credential stuffing, phishing | passkeys first, TOTP, rate limits, breached-password check (k-anonymity), device binding |
| Tampering | forged tokens, modified requests | signed JWTs, DPoP, mTLS option, request integrity, CSRF tokens |
| Repudiation | disputed actions | hash-chained audit log, signed webhook events |
| Information disclosure | token leak, tenant escape, PII dump | BFF pattern, sealed cookies, RLS, field encryption, blind indexes, log redaction |
| Denial of service | login flood, token endpoint abuse | per-IP/tenant/client token buckets, proof-of-work challenge on registration (optional), connection limits |
| Elevation of privilege | scope confusion, tenant confusion, AAL downgrade | server-side scope validation, tenant from issuer only (never from body), AAL enforcement |
| SSRF | webhook URLs | DNS resolve + private/link-local/metadata IP deny, no redirects, egress allowlist |
| Supply chain | dependency compromise | vendored deps, `govulncheck`, SBOM, cosign + provenance, dependency budget |

### 13.2 Anti-enumeration and timing

- Uniform responses and constant-time comparisons on login, registration, reset.
- Registration with an existing email returns success and sends a "you already have
  an account" email — no UI disclosure.
- Argon2id verification runs even for unknown users (dummy hash) to equalize timing.

### 13.3 Audit trail

Append-only, hash-chained:

```
entry_hash = SHA256(prev_hash || canonical_json(event_without_hashes))
```

Events: login success/failure, MFA challenge, passkey added/removed, token issued
(metadata only), refresh reuse detected, key rotation, client change, tenant change,
admin action, export/delete request. **Never** tokens, secrets, plaintext PII.

### 13.4 Assurance gates

| Gate | Tool | Blocks release when |
| --- | --- | --- |
| OIDC conformance | OpenID Foundation suite (basic, config, RP-logout) | any failure |
| SAST | `gosec`, `golangci-lint` | medium+ findings |
| Vulnerability scan | `govulncheck`, Trivy (image) | any reachable CVE |
| Fuzzing | `go test -fuzz` — JWT, JWKS, WebAuthn attestation, SAML XML, SCIM JSON | crash or panic |
| Integration | testcontainers + real Postgres, RLS cross-tenant tests | any tenant leak |
| DAST | ZAP baseline on login + admin | high findings |
| External pen test | before GA | any critical/high open |

Cross-tenant tests are mandatory in CI: a test suite that authenticates as tenant A
and attempts to read tenant B through every API path; any 200 is a build failure.

---

## 14. Observability and operations

| Concern | Approach |
| --- | --- |
| Logs | structured `slog` JSON; redaction middleware removes tokens, cookies, emails, IPs (hashed) |
| Metrics | `auth_attempts_total{method,outcome}`, `tokens_issued_total{grant}`, `login_duration_seconds`, `refresh_reuse_total`, `tenant_isolation_denied_total`, `kms_errors_total`, `webhook_delivery_failures` |
| Traces | OTel spans per request; token issuance and KMS calls as child spans |
| Health | `/healthz` process, `/readyz` DB + KMS + optional Redis |
| Backup | daily `pg_dump` + continuous WAL; **KMS key backup is mandatory** — losing the KEK loses the data |
| DR | RPO 5 min / RTO 1 h target; documented restore drill quarterly |
| SLO | p99 token endpoint < 50 ms; p99 login page TTFB < 200 ms; 99.9% monthly availability |

---

## 15. CI/CD and supply chain

```
PR ─▶ lint ─▶ unit ─▶ integration (pg) ─▶ cross-tenant ─▶ fuzz (smoke)
   ─▶ conformance (main only) ─▶ build ─▶ SBOM ─▶ image scan ─▶ sign
```

- `go mod vendor` committed; builds are offline-capable and reproducible.
- Release: tagged `vX.Y.Z` → GitHub Actions → multi-arch image (amd64/arm64) →
  Cosign keyless signature + SLSA provenance → GitHub Release with SBOM.
- SDK release: `changesets` in `sdk/ts`, published via **npm Trusted Publishing**
  (OIDC, no long-lived token) with `--provenance`.
- Versioning: server semver; OpenAPI versioned `/v1`; SDKs independent but aligned.

---

## 16. Testing strategy

| Layer | Scope | Tooling |
| --- | --- | --- |
| Unit | crypto, claim construction, validators, PKCE, DPoP | stdlib + testify |
| Integration | real Postgres, RLS, migrations, rotation | testcontainers-go |
| Contract | OpenAPI ↔ handler ↔ SDK | generated client round-trip tests |
| Protocol | full flows (code+PKCE, refresh, device) | Go E2E against docker-compose stack |
| Conformance | OpenID Foundation suite | official Docker image in CI |
| Fuzz | all parsers | `go test -fuzz` with corpus in repo |
| Load | 1k login/s, 10k token/s | k6 or vegeta scenarios |
| Chaos | pod kill during key rotation, DB failover | compose/k8s scripts |
| Security | ZAP, cross-tenant suite, dependency audit | CI |

**Coverage rule:** 90% on `internal/crypto`, `internal/oidc`, `internal/session`,
`internal/tenancy`; 75% overall. Security-critical packages may not regress.

---

## 17. Phase plan (34 weeks, small team)

| Phase | Weeks | Deliverables | Exit criteria |
| --- | --- | --- | --- |
| **P0 Foundation** | 1–2 | repo, LICENSE, CI, Dockerfile, compose, config, logger, health, migration harness, ADR process | `docker compose up` serves `/healthz`; CI green |
| **P1 Identity core** | 3–8 | discovery, authorize, token, jwks, userinfo; passkeys; sessions; login UI; single tenant | RFC-compliant code+PKCE login from a test SPA; conformance "basic" subset |
| **P2 Tenancy & admin** | 9–14 | tenants, RLS everywhere, client registry, admin API + console, audit chain, key rotation, rate limits | cross-tenant suite passes; key rotation with zero downtime |
| **P3 SDKs & senders** | 15–22 | TS suite + Next/React/Express/Fastify/Hono/Vue/Nuxt adapters, mobile SDKs, device flow, DPoP, refresh rotation | conformance **basic + config + RP-logout green**; two demo apps shipped |
| **P4 Product & federation** | 23–34 | developer portal, docs (SEO), OpenAPI-generated SDKs, SAML SP, SCIM, webhooks, quotas, orgs, GA hardening, external pen test | pen test clean, docs published, 3 pilot tenants live |

Roughly **9–18 months** to full product maturity beyond P4 (additional federation,
policy engine, enterprise features). Stated up front so scope is a choice, not a surprise.

---

## 18. Risks

| Risk | Impact | Mitigation |
| --- | --- | --- |
| Scope creep into "build everything" | timeline | hard phase gates; external-dev features only in P4 |
| OIDC conformance gaps | interop failures | conformance suite in CI from P3, not at the end |
| KMS/key loss on self-host | total data loss | mandatory key backup docs, `keystone doctor` preflight, tested restore |
| Crypto mistakes | catastrophic | audited primitives only, fuzz + review on every crypto diff, external audit before GA |
| SAML XML complexity | security bugs | phase 4, isolated package, fuzz + XML-hardening defaults |
| Mobile SDK effort underestimated | delay | thin wrappers over system browser + platform passkeys; no custom crypto |
| Solo-maintainer bus factor | continuity | ADRs, runbooks, high test coverage, boring dependencies |

---

## 19. Non-functional targets

| Metric | Target |
| --- | --- |
| Token endpoint p99 | < 50 ms (excluding KMS cold start) |
| Login page TTFB p99 | < 200 ms |
| Throughput (single 2 vCPU / 2 GB) | ≥ 1,000 logins/min, ≥ 5,000 token/min |
| Binary size | < 30 MB container |
| Idle memory | < 60 MB |
| Availability | 99.9% monthly |
| RPO / RTO | 5 min / 1 h |

---

## 20. Open questions

| # | Question | Needed by |
| --- | --- | --- |
| Q1 | Pricing/billing for hosted offering, or self-host only? | P4 |
| Q2 | Custom domains for tenants in v1 or v1.1? | P2 |
| Q3 | Direct social login (Google/GitHub) in core UI, or via generic OIDC only? | P1 |
| Q4 | Is a policy/authorization engine (RBAC/ABAC) in scope for v2? | post-GA |
| Q5 | Enterprise SSO (SAML IdP-initiated) required by first pilot customers? | P4 |
| Q6 | Data residency: per-tenant region pinning? | post-GA |

---

## 21. Decision log (ADRs)

| ID | Decision | Rationale | Status |
| --- | --- | --- | --- |
| D1 | Build a new server rather than fork Keycloak/Zitadel/Ory | ownership, leanness, modern UX; no inherited 33k-commit burden | accepted |
| D2 | Go as core language | velocity at full-product scope, static binary, IAM ecosystem, crypto maturity | accepted |
| D3 | Own protocol logic, audited crypto primitives, no OAuth framework | security + ownership without hand-rolled crypto | accepted |
| D4 | PostgreSQL + RLS, `pgx` + `sqlc`, no ORM | explicit SQL on isolation-critical paths | accepted |
| D5 | Server-rendered login UI, zero third-party JS | minimize attack surface on the most sensitive page | accepted |
| D6 | Dual-mode default: ES256 tokens, EdDSA opt-in | client compatibility first | accepted |
| D7 | Opaque, hashed, rotating refresh tokens | revocability and theft detection | accepted |
| D8 | BFF pattern for SSR web apps | tokens never reach the browser | accepted |
| D9 | Monorepo (core + SDKs + docs + deploy) | atomic cross-cutting changes, one CI | accepted |
| D10 | Compose and Helm both first-class | self-hosters on VPS and teams on k8s are both real users | accepted |
| D11 | Apache-2.0 license | ecosystem parity with Keycloak/Ory/Zitadel; patent grant | accepted |
| D12 | npm scope `@hilbras`, public registry, Trusted Publishing | frictionless external adoption; no long-lived tokens | accepted |
| D13 | Astro for docs/marketing, `noindex` on auth endpoints | SEO where it applies, none where it hurts | accepted |
| D14 | No implicit flow, no password grant, no request URIs | OAuth 2.1 alignment; attack surface reduction | accepted |

Superseding a decision requires a new ADR in `docs/adr/` referencing the old ID.

---

## 22. Glossary

| Term | Meaning |
| --- | --- |
| **Tenant** | Isolation boundary; owns users, clients, keys and policy |
| **Realm** | Keycloak's equivalent concept; intentionally not reused here |
| **AAL** | Authenticator Assurance Level (aal1/aal2) |
| **BFF** | Backend-for-frontend; server holds tokens, browser holds only a session cookie |
| **DEK / KEK** | Data Encryption Key / Key Encryption Key (envelope encryption) |
| **Blind index** | HMAC of a normalized value used for equality lookup without plaintext |
| **DPoP** | Demonstrating Proof of Possession (sender-constrained tokens) |
| **PAR** | Pushed Authorization Request (RFC 9126) |
| **SCIM** | System for Cross-domain Identity Management (provisioning) |

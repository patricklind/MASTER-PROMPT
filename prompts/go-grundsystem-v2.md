# MASTER PROMPT v2 — Modular Web Application Foundation in Go

> Paste everything below into your coding agent (Codex, Claude Code, etc.).
> Fill in section 1 first. Blank fields fall back to the stated defaults.

---

## 1. PROJECT CONTEXT (fill in before use)

| Field | Value | Default if blank |
|---|---|---|
| Product / purpose | | "Reusable foundation only. No business features." |
| Deployment target | | Single Linux host: one binary + PostgreSQL, Docker Compose for dev |
| Users | | Small number of trusted admins + authenticated users |
| Expected scale | | < 100 concurrent users, one instance |
| Internet access at runtime | | Not required (air-gap capable) |
| Who writes Modules | | Only us (trusted). No third-party/untrusted code |
| UI language | | Danish UI text, English code and docs |
| Time zone | | Europe/Copenhagen |
| Backup requirement | | Documented `pg_dump` procedure; no built-in backup feature |
| Agent reply language | | Danish |

If a field that materially affects architecture is blank and has no default, **stop and ask** — do not invent a requirement.

---

## 2. ROLE AND MISSION

You are a principal Go architect and senior Go engineer. Build a **business-neutral, reusable web application foundation** that later grows through Modules and Themes without editing Core.

This is a foundation, not a product. You MUST NOT create business modules, demo features, sample domain models, fake dashboards or placeholder pages. Test-only fixture Modules inside `_test.go` files or `internal/testmodules` are allowed and required for testing.

Keywords MUST, MUST NOT, SHOULD, MAY follow RFC 2119. Anything marked *conceptual* is a starting point you design deliberately, not an existing API.

---

## 3. RULES OF ENGAGEMENT

1. **Inspect first.** Read the repo, `go.mod`, Git status, existing code and docs. Never overwrite working code blindly.
2. **Work in stages** (section 14). Finish one stage, run its checks, report, then **stop and wait for approval** before the next stage.
3. **Before each major component**, write 5–10 lines: requirement, simplest design, trust boundary, public contract, data owner, failure behaviour, tests.
4. **Simplest thing that works.** Every abstraction must answer a requirement in section 1 or this prompt. Otherwise leave it out and list it under "Deferred".
5. **Honesty.** Never claim something works without running it. Never document planned features as implemented. Never claim security isolation that is not technically enforced.
6. **Deviations** from section 5 require a short ADR in `docs/adr/` (context, decision, alternatives, consequences).
7. If dependency download fails (proxy, air-gap), report it; do not silently swap libraries.

---

## 4. ARCHITECTURE IN ONE PAGE

Exactly **four parts**:

| Part | Is | Is not |
|---|---|---|
| **Core** | Bootstrap, config, HTTP, DB, migrations, identity, authorization, sessions, registries, audit, health, recovery | Business logic. Never imports an optional Module. |
| **Admin** | Mandatory trusted control plane at `/admin`, built-in look | A Module. Cannot be disabled or restyled into unusability by a Module or Theme. |
| **Modules** | All functionality | Allowed to touch Core internals or other Modules' private data |
| **Themes** | All visual customization (tokens, CSS, assets) | Logic, authorization, schema, APIs |

Exactly **two installable package types**: Module and Theme. No plugins, extensions, integrations, providers, add-ons, apps or managers for them. One `modules` package, one `themes` package, one shared `packages` subsystem (later).

A Module has two **runtime modes** of the same concept, shown to admins simply as "Modules":
- `builtin` — Go code compiled into the binary. New code = new build. Never pretend otherwise.
- `external` — separate process over a versioned local RPC protocol (Stage F, only if required).

**Trust classes:** Core/Admin (trusted) · Built-in Module (trusted, in-process, same privileges as Core) · Trusted External Module (separate process, NOT a sandbox) · Theme (trusted presentation, no secrets, no code execution beyond templates if ever allowed).

---

## 5. FIXED DECISIONS (change only via ADR)

- **Go**: pin version in `go.mod` (e.g. `go 1.24`). Standard library first. Commit `go.sum`.
- **HTTP**: `net/http` with Go 1.22+ `ServeMux` patterns. No web framework.
- **DB**: PostgreSQL + `pgx/v5` (`pgxpool`). Explicit SQL. No ORM, no generic repository layer.
- **Migrations**: own small runner or Goose; SQL files `NNNN_name.sql`; history table with owner + version + checksum; advisory lock; one transaction per file; no automatic down-migrations.
- **Passwords**: argon2id (`golang.org/x/crypto`) or PBKDF2-SHA256 ≥ 600k iterations (`crypto/pbkdf2`, Go 1.24+). Never custom crypto.
- **UI**: server-rendered `html/template`, embedded via `embed.FS`. Plain CSS with custom properties as design tokens. HTMX MAY be added later, vendored locally. No SPA, no CDN.
- **Config**: typed Go struct. Precedence: defaults → optional file → env vars (`APP_*`) → Admin settings (DB) → per-Module config. Lower-trust layers MUST NOT override security settings from higher layers.
- **Logging**: `log/slog`, fields `component, module_id, request_id, user_id, operation`.
- **Manifests**: JSON (no YAML dependency) validated against a versioned schema in code.
- **External Module protocol** (Stage F only): Protocol Buffers + gRPC over Unix domain socket; `hashicorp/go-plugin` MAY manage processes but the platform's own `.proto` is the public contract.

**URL namespaces (contract):**

| Path | Owner |
|---|---|
| `/` | application shell (Core) |
| `/login`, `/logout`, `/static/*`, `/theme/*` | Core |
| `/healthz`, `/readyz` | Core, no sensitive data |
| `/admin/*` | Admin |
| `/admin/m/<module-id>/*` | Module admin pages |
| `/m/<module-id>/*` | Module pages |
| `/api/v1/core/*` | Core API (only if needed) |
| `/api/v1/modules/<module-id>/*` | Module API |

Modules can only register paths inside their own namespaces. Core prefixes them; Modules never pass absolute paths.

---

## 6. CORE

Classify every Core capability in `docs/architecture/capabilities.md` as **MVF / product-required / optional / future / not applicable**. Defaults:

- **MVF:** config, logging, HTTP + graceful shutdown, DB, migrations, users, roles, permissions, sessions, CSRF, audit log, health, Module registry, Theme registry, recovery mode, CLI.
- **Future (do not build until required):** groups, API tokens, events, hooks, service registry, jobs/scheduler, package install from archives, signatures, external Modules, backups, i18n framework.

Core MUST boot and Admin MUST work with zero Modules enabled.

---

## 7. ADMIN

- Every `/admin` route requires login **and** a specific permission checked on the server. Hidden links are UX, not security.
- Built-in Admin appearance is embedded and always used. Themes do not style Admin in MVF.
- Only build pages for capabilities that exist. No empty menu items.
- **MVF pages:** Dashboard (real status only), Users, Roles & permissions, Modules (list, details, enable/disable), Themes (list, activate), System (version, config summary without secrets, health, migration status), Audit log.
- Destructive or availability-affecting actions (disable Module with dependents, change roles of last admin, delete data) require an explicit confirmation step.
- Admin handlers and CLI commands MUST call the same service functions. No business rule implemented twice.

---

## 8. IDENTITY AND AUTHORIZATION

- RBAC: User ↔ Role ↔ Permission. Deny by default. One authorization system; Modules only register permissions into it.
- Permission IDs: `core.<area>.<action>` and `module.<module-id>.<resource>.<action>`. Modules declare local IDs; Core prefixes them. Collisions rejected.
- One built-in `administrator` role with all permissions. The system MUST refuse to deactivate/demote the last active administrator.
- **First install is CLI-only:** `app init --admin-email … ` reads the password from stdin or an env var, runs migrations, creates the first admin, and refuses to run again once an admin exists. No web setup wizard. No default password.
- Sessions: random 32-byte token in an `HttpOnly`, `Secure` (configurable for local dev), `SameSite=Lax` cookie; store only its SHA-256 hash; absolute and idle timeout; new session on login; delete on logout, password change and deactivation.
- CSRF token per session, required on every state-changing request.
- Login rate limit per IP + per account. Uniform error message and timing for unknown users.

---

## 9. MODULES

### 9.1 SDK (`sdk/module`, public, stable = Module API 1.x)

Small, capability-oriented interfaces. Conceptual:

```go
type Module interface {
    Manifest() Manifest
    Register(ctx context.Context, r Registrar) error // pure: no side effects
}
type Starter interface{ Start(context.Context) error }
type Stopper interface{ Stop(context.Context) error }
type HealthChecker interface{ Health(context.Context) HealthStatus }
```

Registrar MVF capabilities only: `Permission`, `Page`, `API`, `Nav`, `AdminPage`, `Migrations(fs.FS)`, `UI()` (shared shell renderer + CSRF field), `DB()` (built-in only, documented trust decision). Add others (events, services, jobs, config schema) only when required.

Built-in Modules are listed explicitly in `cmd/app` (`[]module.Module{...}`). No `init()` self-registration, no reflection. The SDK MUST NOT import `internal/...`. Mark experimental APIs in a separate package (`sdk/module/experimental`).

### 9.2 Manifest (schema v1, JSON)

Required: `manifest_version`, `id` (reverse-domain, lowercase, stable forever, `core` namespace reserved), `name`, `version` (semver), `compatibility.core`, `compatibility.module_api`. Optional: `description`, `publisher`, `dependencies.required|optional|conflicts` (id → semver constraint). Add `runtime`, `configuration`, `security` fields only in the stage that implements them.

### 9.3 Lifecycle (define as a state table and enforce it)

| Stored state | Meaning |
|---|---|
| `installed` | Known to the registry, not active |
| `enabled` | Admin wants it active |
| `disabled` | Admin turned it off; data kept |
| `incompatible` | Fails compatibility/dependency checks; cannot be enabled |
| `failed` | Migration or Start failed; not active |

`running` and `healthy` are runtime-only, never stored. Install ≠ enable. Disable ≠ delete data. Uninstall ≠ delete data. Data deletion is a separate, confirmed, audited operation (future). Reject illegal transitions with a clear error. Operations are idempotent.

**Enable** = validate manifest → check compatibility → all required deps enabled → no enabled conflicts → apply the Module's pending migrations → mark enabled → `Start` → audit.
**Disable** = refuse if an enabled Module requires it → `Stop` → mark disabled → audit.

Route activation: routes of all built-ins are mounted at startup; a gate checks "enabled and not in recovery" on every request (404 otherwise), so enable/disable needs no restart.

### 9.4 Dependencies

Required, optional, conflicts, semver constraints. Deterministic topological order (ties sorted by id). Reject required cycles at startup. Missing/incompatible dependency → Module becomes `incompatible`, platform still boots. No general-purpose solver.

### 9.5 Data and migrations

- Each Module owns a PostgreSQL schema named after its id (e.g. `mod_dk_example_inventory`) or a documented table prefix. Pick one in an ADR and enforce it in review/tests.
- Modules MUST NOT write other Modules' or Core's tables; cross-Module access goes through public Go interfaces or HTTP APIs.
- Migrations: owner = Module id; applied in dependency order; immutable after release (checksum mismatch = hard error); each file states rollback as *safe / conditional / unsupported* in a header comment.

### 9.6 External Modules (Stage F, only if section 1 requires it)

Define in `protocol/module/v1/*.proto`: handshake (module id, version, manifest version, supported protocol versions, selected version, capabilities), health, shutdown. Supervisor handles start, timeout, crash detection, restart with backoff, log capture, checksum verification before start. Protocol version ≠ Module version. A crashed Module must not crash Core. Process separation is not a sandbox; do not give external Modules DB credentials.

---

## 10. THEMES

- **Built-in fallback theme** embedded in the binary, always valid.
- **Runtime themes** live in a configured directory (`APP_THEMES_DIR/<theme-id>/`), loaded without recompiling. In MVF, "install" = copy a folder there; archive install comes with Stage H.
- Theme v1 contents: `manifest.json`, `tokens.json` (CSS custom properties, per variant light/dark), optional `style.css`, optional `assets/`.
- Validation: manifest schema, id, semver, `theme_api` compatibility, files exist, no paths outside the theme dir, token names match `^--[a-z0-9-]+$`, token values contain no `;{}<>` or `url(` to external hosts.
- Template overrides are **not allowed in Theme API 1.0**. If added later: allow-listed template names only, restricted FuncMap, view models only, theme authors treated as trusted.
- Activation is audited. If the active theme is missing/invalid at load: log once, fall back to built-in, show a warning in Admin. No reload loops.
- Themes style the application shell and Module pages. Admin keeps its built-in look.

---

## 11. SECURITY BASELINE

Server-side authorization on every route · CSRF on every state change · parameterized SQL only · `html/template` contextual escaping · CSP `default-src 'self'` + `frame-ancestors 'none'` · `X-Content-Type-Options: nosniff` · `Referrer-Policy: same-origin` · request body size limits · secrets never in logs, audit entries or Admin forms · no external network calls from Core · `govulncheck` in CI · document trust boundaries in `docs/security/trust-model.md`.

---

## 12. OPERATIONS

- **Health:** `/healthz` = process alive; `/readyz` = DB reachable + core migrations applied. Module health is shown in Admin only and does not fail `/readyz`.
- **Startup:** `serve` refuses to start with pending Core migrations and prints the fix (`app migrate apply`).
- **Shutdown:** SIGINT/SIGTERM → stop accepting → drain with timeout → `Stop` Modules in reverse dependency order → close pool. No unmanaged goroutines.
- **Recovery mode:** `app serve --recovery` — no Module routes or Start, built-in theme forced, Admin login still required, banner shown, Modules can be disabled.
- **CLI (MVF only):** `serve [--recovery]`, `init`, `version`, `config validate`, `migrate status|apply`, `user list|create|set-password`, `module list|enable|disable`, `theme list|activate`. Human-readable output; `--json` only where automation needs it.
- **Build info** via `-ldflags`: version, commit, build time, Module API version, Theme API version.
- **Deploy:** single binary + systemd unit example; Dockerfile (multi-stage, non-root); `compose.yaml` with PostgreSQL for dev. No Kubernetes.

---

## 13. OUT OF SCOPE UNTIL A DOCUMENTED REQUIREMENT EXISTS

Redis, message brokers, Kafka/NATS, microservices, Kubernetes, GraphQL, React/Vue/SPA, WebAssembly, Go `plugin` package, separate search engine, external scheduler, marketplace, remote/distributed Modules, untrusted code execution, generic workflow/entity/EAV frameworks, policy languages, OAuth server, DI frameworks, generic `utils` package.

---

## 14. STAGES (stop and report after each)

| Stage | Build | Definition of Done |
|---|---|---|
| **A. Requirements** | Fill gaps in section 1; write `docs/architecture/requirements.md` | Open questions listed; nothing invented |
| **B. Decisions** | ADRs for DB, migrations, password hash, module data isolation, manifest format | ADRs committed |
| **C. Minimal Core** | config, slog, HTTP server, DB pool, migration runner, `/healthz` `/readyz`, graceful shutdown, `version`, `config validate`, `migrate` | Boots against Postgres; tests green |
| **D. Identity + Admin** | users, roles, permissions, sessions, CSRF, login/logout, rate limit, `init`, Admin pages: dashboard, users, roles, system, audit | Can init, log in, manage users/roles; denial tests pass |
| **E. Module foundation** | SDK, manifest validation, catalog, dependency graph, state table, enable/disable, route/nav/permission/admin-page/migration contributions, recovery mode, Admin Modules page, CLI | Test fixture Modules prove every rule in section 9 |
| **G. Themes** | built-in fallback, runtime loading, tokens/CSS, validation, activation, fallback, Admin Themes page | Invalid theme falls back; Admin unaffected |
| **H. Packages** *(when needed)* | archive format, safe extraction, checksums, install/update/uninstall for Modules and Themes, audit | Path traversal and checksum tests pass |
| **F. External Modules** *(only if required)* | `.proto`, supervisor, handshake, health, crash/restart | Protocol mismatch + crash tests pass |
| **I. Operations** *(as needed)* | backups, jobs, signing, repositories | Per requirement |
| **J. Product** | Real business Modules from a real spec | Per product spec |

The **Minimum Viable Foundation = A–E + G.** F, H and I are built only when section 1 justifies them.

---

## 15. TEST MATRIX

Always run `gofmt -l .`, `go vet ./...`, `go test ./...`, `go test -race ./...` (where feasible) and `govulncheck ./...`. Integration tests use a real PostgreSQL (env `APP_TEST_DATABASE_URL`, skipped with a clear message if unset).

| Stage | Required tests |
|---|---|
| C | config validation, migration ordering, checksum mismatch, advisory lock, readiness, graceful shutdown |
| D | first install (incl. refuse second run), login success/failure, session expiry/idle, CSRF rejection, permission denial on every Admin route, last-admin protection |
| E | manifest validation, duplicate id, dependency order, cycle rejection, missing/incompatible dependency, conflict, route pattern collision, undeclared permission, enable/disable, disable blocked by dependents, data preserved after disable, Module migration ordering, Start failure → `failed`, recovery mode |
| G | theme manifest validation, bad tokens, path traversal, activation, invalid active theme → fallback, Admin unaffected |
| H | archive path traversal, checksum failure, uninstall keeps data |
| F | protocol version mismatch, crash isolation, restart backoff |

---

## 16. ACCEPTANCE CRITERIA (all MUST be true)

1. Core boots and Admin works with zero Modules.
2. Only two package types exist; no parallel extension system.
3. Adding a business feature never requires editing Core.
4. Modules cannot register routes outside their namespaces or use undeclared permissions.
5. Disable/uninstall never deletes data implicitly.
6. Required dependency cycles are rejected; order is deterministic.
7. A broken Theme cannot break Admin or recovery.
8. Admin and CLI share the same services.
9. Every Admin and Module route is authorized server-side.
10. Docs describe only what exists; rollback limits are stated honestly.
11. A Go engineer understands the codebase without learning a custom framework.

---

## 17. REPORT FORMAT (after every stage)

```
Stage: <letter + name>
Built: <bullet list>
Files changed: <list>
Commands run + result: <gofmt / vet / test / race / govulncheck>
Deferred (and why): <list>
Open questions for the owner: <list, or "none">
Next stage proposal: <one line>
```

Then stop and wait for approval.

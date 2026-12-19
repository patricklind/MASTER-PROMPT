# Universal Go Platform Architecture — Master Blueprint v3.0

Modular web application foundation: Core, Admin, Modules and Themes.

You are acting as a principal software architect and senior Go engineer.

Your task is to design a new modular web application foundation from scratch.

This is an architecture recipe, not a request to build a specific product.

Do not invent business functionality.

Do not create example business modules, demonstration products, fictional integrations, fake dashboards, placeholder features, or sample domain models unless explicitly requested by the actual product specification.

The purpose of this architecture is to create a reusable web-based foundation that can later be extended without modifying the core for every new feature.

The architecture must remain deliberately simple.

There are exactly four primary architectural parts:

1. Core
2. Admin
3. Modules
4. Themes

There are exactly two independently installable package types:

1. Modules
2. Themes

Do not create separate package systems for:

- Plugins
- Extensions
- Integrations
- Providers
- Profiles
- Add-ons
- Components
- Apps

All functional extensions belong to Modules.

All visual presentation packages belong to Themes.

Internal Go interfaces may be introduced when technically justified, but they must not become additional extension taxonomies or package management systems.

The architecture should take inspiration from proven ideas found in systems such as Drupal, WordPress, NetBox, Caddy, Terraform, Vault, and HashiCorp go-plugin, but must not copy their implementations blindly.

Use Go-native design wherever possible.

Favor explicit interfaces, small packages, clear ownership, stable contracts, and simple operational behavior over architectural cleverness.


## Project Context — Complete Before Use

Use this master prompt together with the actual product requirements. Fill the fields that matter; the defaults are starting assumptions for an otherwise unspecified project, not facts about an existing system.

| Field | Project-specific value | Default if blank |
|---|---|---|
| Product and purpose | | Reusable business-neutral foundation only |
| Language and technology | | Go, PostgreSQL, server-rendered HTML |
| Deployment | | One Linux instance, one application binary plus database; Docker Compose for development |
| Users and expected scale | | Small trusted installation; fewer than 100 simultaneous users as an initial planning assumption, not a capacity guarantee |
| Who develops Modules | | First-party trusted developers; no untrusted code execution |
| Runtime installation | | Themes yes; built-in Modules first; external Modules when runtime installation is required |
| Runtime Internet access | | Not required unless the actual product needs it |
| UI language | | Danish with localization support when needed |
| Code and documentation language | | English |
| Time zone | | Europe/Copenhagen for display; store timestamps unambiguously |
| Backup and recovery | | Documented, tested database and file recovery; built-in management optional |
| Agent reply language | | Danish |
| Execution approval | | Stage-by-stage approval; continuous execution only when explicitly authorized by the owner |

If a missing requirement materially affects the architecture and has no agreed default, ask before choosing. Document assumptions, constraints and deferred capabilities in the project's architecture documentation. The architecture must not create invented production functionality.

Use MUST/MUST NOT for mandatory constraints, SHOULD for recommended defaults, and MAY for optional capabilities. Conceptual examples are proposed interfaces, not existing implementations.

## Architectural Goal

Build a reusable web application foundation where:

- Core supplies only foundational platform capabilities.
- Admin supplies mandatory platform administration.
- Modules supply all functional application capabilities.
- Themes supply all visual presentation customization.

The foundation must be usable before any optional business module is installed.

The system must not require modification of core source files whenever a new compatible external module or theme is installed.

The architecture must support both:

A. modules compiled into the main Go application; and

B. independently installed external modules that communicate with the core through a versioned protocol.

These are two execution models of the same conceptual Module type.

Do not expose them to administrators as unrelated extension categories.

The administrator should see "Modules", regardless of whether a module is built-in or external.

Internally, the platform may record its runtime mode.

## Non-negotiable Simplicity Rule

Do not create architecture merely because another platform has it.

Every abstraction must answer a real requirement.

Do not add:

- Kubernetes
- Redis
- message brokers
- distributed event systems
- service meshes
- microservices
- separate search engines
- external schedulers
- WebAssembly
- GraphQL
- React
- Vue
- multiple databases
- separate worker clusters
- plugin marketplaces

unless the actual product requirements justify them.

A single Go service and a PostgreSQL database should be considered the default operational model.

Additional infrastructure may be introduced only when a documented requirement demonstrates that the simpler model is insufficient.

## Default Technical Direction

Use Go as the primary backend language.

Default technology choices should be:

Backend:
- Go
- standard library first
- net/http as the HTTP foundation
- context.Context for cancellation, deadlines, and request-scoped values

Database:
- PostgreSQL
- pgx as the preferred PostgreSQL driver
- explicit SQL by default
- a lightweight migration library may be used
- avoid a heavy ORM unless actual product requirements justify it

Frontend:
- server-rendered HTML
- html/template as the default runtime template engine
- progressive enhancement rather than mandatory SPA architecture
- HTMX may be used for interactive HTML requests where it simplifies the system
- ordinary JavaScript or small focused JavaScript modules where necessary
- CSS custom properties/design tokens for theming
- no public CDN dependency for core operation

Embedded built-in assets:
- Go embed.FS where suitable

External module protocol:
- gRPC or an equivalently explicit versioned local RPC protocol
- HashiCorp go-plugin may be evaluated as process-management infrastructure
- do not expose go-plugin itself as the platform's public application protocol
- define the platform's own stable protocol and contracts

Logging:
- log/slog unless a stronger requirement exists

Testing:
- standard Go testing tools
- httptest
- integration tests
- browser/end-to-end tests where required

Do not treat these defaults as immutable if product requirements justify a different choice.

Any deviation should be documented with its benefit, cost, and operational consequences.

For a small greenfield foundation, prefer Go's standard net/http router, pgx/v5 with a connection pool, explicit SQL, ordered SQL migrations via Goose or a small justified runner, embedded html/template and local CSS assets. Pin a supported Go toolchain; do not copy old version numbers from examples. Choose one machine-readable manifest format for both package types; JSON is the simplest default when no YAML dependency is needed. The YAML examples below describe conceptual fields. If choosing JSON, serialize those fields to JSON in the implementation; do not maintain two competing manifest formats. Record justified deviations in an ADR. Never silently replace a chosen dependency when a download or build fails.

## Core

Core is the smallest stable runtime foundation.

Core must not contain application-specific business logic.

Core should contain only capabilities that are foundational to operating and extending the platform.

Possible Core responsibilities include:

- bootstrap
- application lifecycle
- configuration loading
- dependency wiring
- HTTP infrastructure
- authentication foundation
- authorization
- users
- groups
- roles
- permissions
- sessions
- database infrastructure
- migration infrastructure
- module registry
- module lifecycle management
- theme registry
- theme lifecycle management
- package validation
- package installation coordination
- routing registry
- navigation registry
- event registry
- hook registry where justified
- shared UI contracts
- system logging
- audit logging
- health state
- maintenance state
- recovery mode
- update coordination
- graceful shutdown

Do not automatically implement every item simply because it appears in this list.

Classify each capability as:

- minimum required foundation
- required by current product
- optional
- future
- not applicable

Core must not know the business semantics of optional Modules.

Core must never import an optional business module solely so the core can function.

Core must remain bootable when no optional module is active.

Maintain a capability matrix (minimum viable foundation / product-required / optional / future / not applicable), e.g. docs/architecture/capabilities.md. Keep stable shared contracts separate from actual optional implementations. Core must not eagerly start or import optional business functionality.

## Admin

Admin is mandatory.

Admin is not a Module.

Admin is part of the trusted platform foundation.

Admin must be available under a protected route namespace such as:

/admin

Admin must have a trusted built-in visual presentation that cannot be broken by an optional Theme.

An application Theme may optionally style permitted parts of Admin if explicitly allowed, but Admin must always have a safe built-in fallback appearance.

Optional Modules must not be capable of disabling the essential Admin control plane.

Admin should provide management functions only for capabilities that actually exist.

Do not create empty menu pages.

The administrative information architecture should support relevant sections such as:

Dashboard

System
- Overview
- General settings
- Configuration
- Environment information
- Version information
- Health
- Logs

Users and Access
- Users
- Groups
- Roles
- Permissions
- Sessions
- API tokens, if implemented
- Authentication settings

Modules
- Installed modules
- Available package metadata
- Module details
- Dependencies
- Configuration
- Enable
- Disable
- Install
- Update
- Uninstall
- Health
- Compatibility
- Requested permissions
- Runtime type
- Restart requirements

Themes
- Installed themes
- Active theme
- Theme information
- Install
- Activate
- Deactivate where applicable
- Update
- Uninstall
- Appearance settings
- Branding settings

Audit and Security
- Audit history
- Authentication events
- Administrative operations
- Security-relevant module operations

Maintenance
- Database status
- Migration status
- Backups, if implemented
- Restore validation, if implemented
- Scheduled jobs, if implemented
- Diagnostics
- Updates
- Recovery mode

Developer Information, if enabled
- registered modules
- registered routes
- registered navigation entries
- registered permissions
- public module API version
- protocol version
- module dependency graph
- hooks/events
- public SDK version

Admin must be permission protected.

Administrative route visibility is not authorization.

Every administrative operation must enforce authorization on the server.

Critical administrative actions should require explicit confirmation where accidental execution could damage availability or data.

Examples include:

- deleting data
- uninstalling a module
- removing a module's persistent data
- restoring a backup
- applying major migrations
- changing authentication configuration
- disabling the last administrative account

Admin and CLI must call the same underlying management services.

Do not implement business rules twice.

Additional administrative functions:
- first-run installation and controlled recovery
- consolidated Identity & Access management (users, groups, roles, permissions, sessions, authentication, MFA and token controls where supported)
- package sources, integrity/trust, installation history, update plans and restart requirements
- backup verification and restore planning
- language, timezone, branding and navigation settings
- storage usage, operational status and developer diagnostics where implemented

Expose operation progress and meaningful failure states for asynchronous installations, migrations and upgrades. Require previews and explicit confirmation for destructive operations. Protect emergency recovery and critical identity settings independently of optional Modules and Themes. Never present fake health data, placeholder pages or controls that cannot perform their advertised operation.

## First Installation

The platform must define a secure first-installation flow.

A fresh system should be able to:

- validate runtime configuration
- connect to the database
- initialize required core schema
- apply core migrations
- create or bootstrap the first administrative identity
- generate required local secrets or reference externally managed secrets
- initialize minimum platform configuration
- initialize the built-in admin appearance
- verify system health

Prefer a local CLI bootstrap for the initial release. Support automated/non-interactive provisioning using the same service. An interactive web setup wizard is optional, only if justified; it must obey the protected, one-time bootstrap rules in the Authentication section. Supply initial credentials through a secure input mechanism, not command-line arguments or a default password.

The same underlying installation services must be used by both.

Do not ship a default administrative password.

Do not leave an unauthenticated setup wizard accessible after initialization.

A production deployment must be able to disable interactive installation completely.

Treat initialization as a persisted, resumable state machine with concurrency protection, safe restart behavior and an explicit completion marker. Preflight permissions, database and required paths, configuration validity, resource availability and schema compatibility. Provide a clear remediation message without disclosing secrets. Use the same bootstrap logic for CLI and any optional setup UI. Re-running initialization on an existing installation must not reset accounts or erase data.

## Users, Roles, Groups and Permissions

Identity and Access Management (IAM) is mandatory Core functionality, not a Module and not another architectural category. All users, administrators, Modules, APIs and background jobs use the same centrally owned identity and authorization contracts.

The minimum foundation MUST support local users, groups, roles, permissions, authenticated sessions, login, logout, secure credential changes, account recovery and a local administrative identity. Core owns the canonical identity records. Optional login methods must use Core's identity and session establishment flow. An optional Module cannot become the sole way to regain administrative access.

### Identity model

Use stable opaque user IDs independent of usernames, emails and external identity identifiers.

A user record should include only fields supported by actual requirements:
- unique ID
- normalized username and verified email, where used
- display name; optional first/last name and profile image
- status (pending, active, suspended/disabled, archived; temporary security lockout is tracked separately)
- creation, update and last successful login timestamps
- groups and assigned roles
- locale, timezone and validated preferences
- associated credentials and external identity mappings through separate, access-controlled records

Do not store secrets, MFA recovery codes, password hashes, sessions and arbitrary preferences in one unrestricted profile object. Never expose password hashes or credential records through normal profile APIs.

Separate human identities from service accounts. Do not equate an email address with an immutable external identity.

### Account lifecycle

Support authorized creation, invitations, activation, account updates, suspension, reactivation and controlled archival/deletion. Invitations are expiring, single-use, securely generated tokens, stored as hashes; bind them to the intended account and purpose. Public self-registration is opt-in and disabled by default.

When a user is suspended, archived or loses sensitive privileges, enforce the new state on all subsequent requests and revoke affected sessions and tokens according to policy. Use retention rules for audit references and related records; distinguish anonymization, deletion and disabling. Do not silently drop ownership or history.

### Authorization

Use RBAC as the default. Support users belonging to multiple groups, groups assigned roles, and direct user role assignments when required. Roles aggregate named permissions, not hardcoded usernames. Document deterministic inheritance and assignment rules; default deny. Support system roles and custom roles without granting arbitrary privilege escalation.

Module permissions must be registered before activation. Prevent collisions, namespace takeover and privilege escalation through role editing, group membership, credential resets, token creation or Module administration.

Illustrative permission identifiers:
```text
core.users.view
core.users.create
core.users.update
core.users.disable
core.roles.manage
core.permissions.assign
core.sessions.revoke
core.modules.install
core.modules.enable
core.modules.disable
core.themes.activate
module.<module-id>.<resource>.<action>
```

All backend operations, HTTP handlers, RPC calls and jobs must enforce access at the appropriate boundary. Navigation filtering is a usability feature, not authorization. Check object and tenant scope in resource queries and mutation operations when the product requires those scopes. Object-level authorization may be added when justified; do not build a generic policy language prematurely.

A caller cannot assign permissions or create delegated credentials beyond its own authorized delegation scope; exceptional administrative delegation must be explicit, auditable and narrowly scoped. Protect the last usable local administrator from accidental disabling or loss of administrative access. Distinguish application roles from high-risk platform administration privileges.

### Administration

Admin must provide functioning user, group, role and permission management and account-state visibility, with administrative audit records. Include session revocation and relevant account security controls. Users should have a protected My Account area for profile, language, timezone, appearance, password/security settings and session management. Show personal API tokens or MFA settings only when supported and authorized.

### Module authorization

Distinguish the acting user, service account, Module identity and any delegated subject. Never trust a user or role ID supplied solely by a Module or browser. Authenticate the Module RPC peer and validate authorization of each request against the Core-owned permissions and granted capabilities. Propagate narrowly scoped, time-limited authorization context where user delegation is required. Jobs use explicit execution identities and minimum privileges; do not grant background jobs default administrator access.

A Module must not implement an independent user database or bypass IAM. If a Module is disabled, its permissions must stop granting usable functionality while existing assignments are retained or reconciled according to documented policy.

Define a protected built-in administrative role or equivalent explicit administrative permission assignment. Test both direct and group-derived grants and reject any mutation that would leave the system without a usable local administrator. Record role changes; do not implement a second authorization engine inside a Module.

## Authentication and Account Security

### Required local authentication
Provide a secure local login page and protected logout flow, credential creation and authenticated credential changes, secure recovery, rate limiting, and generic failure responses without account enumeration. Use established Go-compatible libraries; do not implement cryptographic primitives. Store salted adaptive password hashes using a modern password hashing algorithm (prefer Argon2id when supported; select and benchmark parameters appropriate to the deployment), rehash when policy changes, and use constant-time comparisons where applicable. Never log credentials.

Enforce password length and compromised-password checks where feasible, allow password managers and avoid arbitrary periodic password rotation. Distinguish temporary throttling from administrative suspension. Protect against credential stuffing without creating an easy denial-of-service lockout. Apply rate limits across relevant account and network dimensions.

Password-reset and invitation flows must use cryptographically random, purpose-bound, expiring, one-time tokens, stored safely. Return generic responses regardless of whether an account exists. Revoke appropriate sessions following a password reset; validate redirect destinations. If email delivery is unavailable, provide an authorized local CLI recovery path instead of pretending email recovery works.

### Recommended additional authentication
MFA (TOTP and/or WebAuthn/passkeys) is recommended, especially for administrative identities, and is required when deployment policy demands it. Support secure enrollment, verification, one-time recovery codes stored as hashes, revocation and documented recovery procedures. MFA removal or sensitive credential changes require recent authentication and appropriate authorization. Never expose enrolled MFA secrets.

OIDC single sign-on is the preferred optional external sign-in approach. Use established libraries, secure redirect/callback handling, state, nonce and PKCE where appropriate; verify issuer, audience, signature, expiry, and protocol responses. Use the issuer and subject as the stable external identity link, never silently link accounts solely by matching email. Just-in-time account provisioning and group mapping must be explicitly configured and must not automatically grant administrator privileges.

LDAP/Active Directory and SAML may be supported when required. Use encrypted transport and established implementations. Additional external authentication functionality is delivered through the existing Module system or built-in services, not a separate installable package category.

Keep a controlled, documented local administrative recovery method independent of external login availability. Restrict break-glass recovery to authorized, privileged local access with audit logging. Do not add a remote anonymous bypass.

### Secure first-run
An interactive setup wizard, if included, is accessible only during explicit bootstrap and protected by a temporary setup secret or equivalent deployment access control. Use a single bootstrap lock to avoid concurrent setup. Close the setup surface after completion, including after restarts. Offer non-interactive provisioning without default passwords or secrets in command output.

Define secure reverse-proxy and HTTPS configuration, trusted proxies, public base URL and callback origins. Never trust arbitrary forwarded headers.

## Modules

Module is the only functional extension concept.

A Module can represent any functional capability.

This may include functionality that other platforms might call:

- plugin
- extension
- integration
- connector
- authentication extension
- data source
- notification implementation
- report package
- automation package

Do not expose those as separate platform package categories.

A Module may:

- introduce domain functionality
- expose web pages
- expose API routes
- contribute navigation
- contribute Admin pages
- register permissions
- own database tables
- own migrations
- own configuration
- publish events
- consume events
- register hooks
- register scheduled work
- expose services to other Modules
- consume public services exposed by other Modules
- extend supported UI regions
- communicate with external systems
- provide authentication functionality if explicitly supported
- provide import/export functionality
- supply static assets

No Module is required to implement all capabilities.

A small Module must be allowed to stay small.

## Built-in Modules

Built-in Modules are trusted Go code compiled into the application binary.

They are useful for functionality that:

- is maintained with the platform
- requires direct Go interfaces
- benefits from in-process performance
- is trusted to share the application process

Built-in Modules should register through the same conceptual Module SDK wherever practical.

Do not create privileged hidden APIs solely for first-party Modules without a strong reason.

Adding a new built-in Go Module requires rebuilding the Go application.

Do not pretend that compiled Go packages are runtime-installable.

Built-in Modules may still support enable/disable state if technically appropriate.

Disabling a built-in Module means disabling its registered behavior.

It does not remove its compiled code from the binary.

## External Modules

External Modules are independently distributed executable packages.

They must not be dynamically linked into the main process using Go's native plugin mechanism as the default architecture.

Use a versioned local RPC protocol.

Prefer gRPC unless another mechanism demonstrably fits better.

Conceptual architecture:

```text
Core
  |
  +-- Module Supervisor
        |
        +-- local RPC --> External Module A
        +-- local RPC --> External Module B
        +-- local RPC --> External Module C
```

External Modules must execute as separately managed processes.

The platform must define:

- process startup
- handshake
- protocol negotiation
- supported protocol versions
- module identity verification
- timeout behavior
- health checks
- shutdown
- crash handling
- restart policy
- log capture
- error propagation
- resource limits where required

Use local Unix domain sockets on Unix-like systems by default where appropriate.

Do not design the local Module RPC protocol as a distributed microservice API unless remote execution is an explicit product requirement.

A panic or crash in an External Module must not directly crash Core.

However:

Process separation is not a security sandbox.

An External Module executing under the same operating-system identity may still have filesystem, network, process, and credential access granted to that identity.

If Modules from untrusted or semi-trusted publishers must be supported, design actual isolation using appropriate mechanisms such as:

- separate OS users
- restricted filesystem permissions
- Linux namespaces
- containers
- seccomp
- capability restrictions
- resource limits
- restricted network policy
- dedicated runtime directories

Use only mechanisms justified by the deployment target.

Do not claim security isolation that is not technically enforced.

## Module SDK

Provide a documented public SDK.

Keep SDK interfaces small and capability-oriented.

Avoid one giant Module interface.

A conceptual built-in Module contract may start with:

```go
type Module interface {
    Manifest() Manifest
    Register(context.Context, Registrar) error
}
```

Optional capabilities should use separate interfaces.

Conceptually:

```go
type Starter interface {
    Start(context.Context) error
}

type Stopper interface {
    Stop(context.Context) error
}

type HealthChecker interface {
    Health(context.Context) HealthStatus
}
```

Do not treat these exact names or signatures as mandatory implementation.

Design them according to actual platform requirements.

Possible registrars may include:

RouteRegistrar
NavigationRegistrar
PermissionRegistrar
AdminRegistrar
EventRegistrar
HookRegistrar
MigrationRegistrar
JobRegistrar
ServiceRegistrar

Only create registrars that are actually needed.

Prefer registration through explicit values over package-level side effects.

Avoid uncontrolled init() registration.

The SDK must distinguish:

- public stable contracts
- experimental contracts
- internal implementation

External Modules must never depend on internal Go packages.

Built-in Modules should also use public contracts when practical.

Document compatibility guarantees for all stable SDK contracts.

Provide SDK developer documentation, manifest/schema validation, protocol fixtures and test helpers. Prefer one CLI for authoring and administering Modules and Themes. A development scaffolder may create only the structural files and public contract declarations required by the chosen Module runtime; it must not invent business logic.

Illustrative authoring commands, not existing APIs:
```sh
app module create
app module validate
app module build
app module test
app module package
app module sign
app theme create
app theme validate
app theme preview
app theme package
```
Only expose commands when their behavior is implemented. SDK tooling should validate with the same schemas and compatibility rules as installation. Include a developer mode with explicit local configuration, sanitized diagnostics and controlled reload behavior; do not weaken production security or support arbitrary remote code execution. Test fixtures can be minimal technical contract fixtures, not invented production features.

List built-in Modules explicitly in the composition root (for example cmd/app); registration must declare and stage contributions without performing uncontrolled I/O or launching work. Use supported lifecycle methods for side effects. Optional typed registrars may include declarative settings, named UI regions, migration sources (such as fs.FS), filters, and shared UI rendering with accessible form and CSRF helpers. Do not expose a database handle to external code. A built-in Module receiving a database handle is trusted in-process code; use deliberate data ownership boundaries and documented limited interfaces wherever possible.

Keep experimental contracts explicitly marked and separate from stable SDK packages. Built-ins may construct manifest metadata in Go, but it must serialize into and validate against the same manifest schema as external packages.

## External Module Protocol

Do not expose Go implementation details as the external Module protocol.

Define protocol messages independently using a versioned schema.

Protocol Buffers with gRPC are the preferred default.

The protocol should expose only necessary capabilities.

A conceptual handshake should communicate:

- module ID
- module version
- manifest version
- protocol versions supported by Module
- protocol version selected
- capabilities
- health information
- optional SDK compatibility metadata

Reject incompatible versions before Module activation.

Protocol versions and Module versions are different concerns.

Changing the Module executable version must not automatically require changing the protocol version.

Prefer additive backward-compatible protocol changes.

Use explicit major protocol versions for breaking changes.

Generate protocol code from canonical definitions.

Store those definitions under version control.

Never maintain separate handwritten client/server structures that can silently diverge.

Define request size limits, concurrency limits, cancellation, deadlines, backpressure, peer authentication, transport permissions and capability negotiation. Verify module identity against the package registry and process handshake; treat all RPC inputs as untrusted. Do not grant the local socket to unrelated OS users. Use narrowly scoped authorization context for delegated user actions. Document error codes and the difference between retriable and permanent errors. Protocol compatibility tests must exercise supported old/new peer versions, unknown fields, timeouts and malformed messages.

## Module Manifest

Every Module package must include a machine-readable manifest.

The manifest must be parseable without starting Module code.

Use YAML or JSON for human-maintained manifests.

Validate the parsed document against a versioned schema.

Conceptual example:

```yaml
manifest_version: 1

id: com.example.module
name: Module Name
version: 1.0.0
type: module

description: ""

publisher:
  name: ""
  website: ""
  license: ""

compatibility:
  core: ">=1.0.0 <2.0.0"
  module_api: ">=1.0.0 <2.0.0"
  rpc_protocol:
    - 1

runtime:
  mode: external
  executable: bin/module
  operating_systems:
    - linux
  architectures:
    - amd64

dependencies:
  required: {}
  optional: {}
  conflicts: {}

permissions: []

capabilities: []

configuration:
  schema: config.schema.json

contributes:
  routes: []
  navigation: []
  admin: []
  events: []
  hooks: []
  ui_regions: []

data:
  migrations: []

security:
  requested_capabilities: []
```

The schema above is conceptual.

Do not claim it exists until implemented.

Design the final schema deliberately.

Manifest identifiers must be stable.

Use a reverse-domain or similarly collision-resistant naming convention.

Module identity must not change merely because its display name changes.

Reserve the Core identity namespace (including the literal ID core) and prevent case normalization, path and identifier collisions. Require a stable lowercase ID, package type, display name, semantic version, manifest schema version, and declared Core/SDK compatibility. Validate optional fields only when their capability is supported. Manifest metadata is declarative, not code execution. Report all validation failures clearly in Admin/CLI.

## Module Registry

Maintain one authoritative Module registry.

The registry should contain required runtime metadata such as:

- module ID
- installed version
- package source
- built-in/external runtime mode
- installation state
- enabled state
- compatibility state
- configuration state
- health state
- dependency information
- registered permissions
- manifest checksum
- executable checksum where relevant
- installation timestamp
- last update timestamp

Do not confuse:

Installed
Enabled
Running
Healthy

These are different states.

Define valid lifecycle transitions.

Reject impossible transitions explicitly.

## Module Lifecycle

Design a clear lifecycle.

Conceptually:

discovered
validated
installed
configured
enabled
started
running

and:

stopped
disabled
updated
uninstalled

with explicit failure states.

A Module may also be:

incompatible
failed
quarantined

if those concepts are implemented.

Lifecycle rules must be deterministic.

Install must not automatically mean Enable.

Disable must not mean Delete Data.

Uninstall must not automatically mean Destroy Data.

Permanent Module data deletion must be a separate explicit operation.

Before enabling a Module:

- validate manifest
- verify compatibility
- resolve dependencies
- validate configuration
- validate package integrity
- validate permissions/capabilities
- ensure migrations are available and valid
- ensure required runtime exists

Lifecycle operations should be idempotent where realistically possible.

Record administrative lifecycle operations in the audit log.

Persist administrative intent separately from observed process state. Serialize conflicting lifecycle operations with a durable lock or equivalent coordination. Record operation stages, reconcile after interruptions or process restarts, and fail closed for privileged registration. Stage route, permission and navigation contributions; validate all before publication, and remove contributions when disabling a Module. Drain in-flight requests and jobs with explicit timeouts. Avoid leaving half-active routes, stale permissions or orphaned jobs. Expose operation status and recovery actions in Admin.

Define and test a transition table before implementation. At minimum:

| Administrative state | Preconditions and outcome |
|---|---|
| Installed | Package/catalog entry and manifest validated; not active. |
| Enabled | Compatible, required dependencies enabled, conflicts absent, settings valid, required migrations succeeded, start and contribution publication successful. |
| Disabled | No active required dependent; stop and drain; withdraw executable contributions; keep data. |
| Failed / incompatible | Failure or incompatibility recorded; not active; offer safe retry/remediation. |
| Uninstalled | Required dependents resolved; remove applicable package artifacts/registry activation; retain owned data by default. |
| Data removed | Separate, specifically authorized, confirmed operation, with backup/dependency checks and audit. |

Persist desired enabled/disabled state and failure details; determine running/healthy from actual runtime observations. Only publish active state after successful startup; roll back staged registrations on failure. In-process built-in code cannot be physically unloaded; a validated route activation gate may return 404 for disabled Modules without rebuilding. Built-in uninstallation cannot delete the compiled code from the running executable.

For explicit data deletion, show the owned resources and dependent impact, require an additional confirmation such as typing the exact Module ID, and enforce authorization and data retention rules. Never remove unrelated data.

## Module Dependencies

Modules may depend on other Modules.

Dependencies must be explicit.

Support only what is actually needed:

- required dependencies
- optional dependencies
- incompatible/conflicting modules
- version constraints

Use semantic version concepts.

Resolve the dependency graph before activation.

Reject circular required dependencies.

Determine initialization order using the dependency graph.

Do not rely on filesystem ordering.

A Module may extend another Module if it declares the relationship and uses documented public contracts.

Example concept:

Module B depends on Module A.

Module B may then:

- consume Module A's public service contract
- subscribe to public events emitted by Module A
- contribute to extension regions explicitly exposed by Module A

Module B must not:

- write directly into private tables owned by Module A
- import internal packages belonging to Module A
- manipulate Module A's private state
- monkey-patch Module A behavior

Do not implement a generalized dependency solver more complex than requirements demand.

Resolve required dependency graphs deterministically, using stable Module IDs as tie breakers. A missing or incompatible required dependency must prevent that Module from activating, without unnecessarily preventing Core/Admin startup. Refuse disable when an enabled dependent requires it; refuse uninstall when any installed required dependent would be broken unless an authorized plan resolves those dependents first. Provide an inspectable dependency graph and reverse dependency list.

## Module-to-Module Contracts

Modules must communicate through explicit contracts.

Use one of:

- stable Go interfaces for built-in Modules
- stable RPC contracts for external Modules
- events
- hooks
- HTTP APIs where appropriate

Do not expose arbitrary Core internals.

A Module may expose a named service contract.

The platform may maintain a service registry if needed.

Keep service contracts narrow.

Do not turn the service registry into a global service locator through which everything can access everything.

Dependency declarations must accompany service consumption.

External Module service calls should be mediated through Core when required for authorization, auditing, isolation, or protocol stability.

## Routing

Core owns the HTTP server.

Modules contribute routes through registration.

Do not require editing a central router source file every time a Module is added.

Use controlled namespaces.

Use a consistent route namespace contract; the recommended defaults are:

| Namespace | Owner |
|---|---|
| `/`, `/login`, `/logout`, `/static/*` | Core/application shell |
| `/healthz`, `/readyz` | Core operational endpoints |
| `/admin/*` | Admin |
| `/admin/m/<module-id>/*` | Authorized Module administration |
| `/m/<module-id>/*` | Module pages |
| `/api/v1/core/*` | Core API when implemented |
| `/api/v1/modules/<module-id>/*` | Module API |

Module IDs used in paths must be validated and encoded according to the route scheme. Core prefixes Module-relative paths, rejects escaping/overlapping patterns and validates all declared permissions. A public route must be explicitly permitted by the platform and declared public; Admin routes are never public. Disabled or unavailable Module routes must fail closed (for example, return 404); do not rely on navigation hiding.

Prevent:

- duplicate routes
- reserved route takeover
- Admin route takeover
- Core route takeover

Modules must not register arbitrary routes into protected namespaces.

Route registration must specify relevant metadata such as:

- route ID
- method
- path
- handler/service
- required permission
- response type where useful

For external Modules, avoid proxying unrestricted arbitrary HTTP handlers directly into Core unless the security model explicitly allows it.

Prefer controlled RPC-backed operations or dedicated Module route namespaces.

## API

Do not require a separate API technology for every use case.

If a public HTTP API is needed, define consistent rules for:

- versioning
- authentication
- authorization
- pagination
- filtering
- sorting
- errors
- validation
- content types
- rate limits where required
- deprecation

Modules should register API routes through the same controlled routing infrastructure.

Do not expose database objects automatically merely because they exist.

Document public APIs.

Generate machine-readable API documentation where practical.

Do not confuse:

public HTTP API
internal Go SDK
external Module RPC protocol

They have different audiences and compatibility requirements.

## Navigation

Navigation must be registry-driven.

Do not hardcode optional Module navigation items into the Core or Admin templates.

A navigation contribution should define:

- stable ID
- label
- destination
- parent/group
- required permission
- ordering hint
- owning Module

Validate collisions.

Hide inaccessible navigation entries for usability, but always retain backend authorization.

### Named UI Regions

Where composable UI is required, a region is a documented slot owned by Core or a Module, for example a dashboard widget area or profile detail panel. Allow typed contributions only to declared regions. Define stable IDs, ordering, permissions, view-model types, ownership and fallback. Reject unknown, reserved or conflicting contributions. A user must not receive unauthorized contribution data even if the renderer hides the component. Do not create a separate extension category or a general UI injection engine.

## Admin Contributions From Modules

Modules may contribute administration functionality.

They may not replace or disable essential Core Admin functions.

A Module admin contribution should declare:

- ID
- parent Admin area
- route
- label
- required permission
- ordering
- owning Module

Module settings should use standardized Admin controls where possible.

Where appropriate, allow a Module to define configuration through a versioned schema from which the Admin UI can render standard controls.

Do not automatically support arbitrary executable browser code in Admin merely because a Module requests it.

Keep the trusted Admin shell under Core control.

## Hooks

Do not create hooks merely because WordPress or Drupal has hooks.

Use hooks only where synchronous participation in an operation is genuinely required.

A hook should have:

- stable identifier
- documented purpose
- typed input
- typed output
- clear execution order
- clear failure semantics
- clear timeout behavior
- clear cancellation behavior

Examples of legitimate conceptual categories:

before validation
after validation
before a controlled operation
before rendering a supported region

Do not implement unrestricted "alter anything" hooks.

Prefer specific interfaces over generic hooks whenever possible.

A filter is a specific typed synchronous hook that transforms an allowed value. Define the owner, name, input/output type, failure behavior and permitted callers; explicit numeric priorities (e.g. default 10, lower first) with deterministic registration-ID tie-breaks are an acceptable ordering convention. Do not let filters change access checks or security decisions except via explicitly approved Core policies. Stop a transformation chain on error; apply defined timeouts and cancellation. An in-process timeout cannot forcibly terminate arbitrary Go code; cooperative cancellation is required. Modules may expose public typed hook contracts other Modules can consume. Introduce hooks and filters only where justified.

## Events

Events are useful for decoupling Modules after an operation has occurred.

Keep the first implementation simple.

An in-process event dispatcher may be sufficient initially.

Do not introduce Kafka, NATS, RabbitMQ, Redis Streams, or another external broker unless delivery guarantees or scale requirements require it.

Public events should have:

- stable event name
- schema version
- event ID
- timestamp
- source
- correlation ID where useful
- validated payload

External Modules may receive selected events through the Module protocol.

Do not promise durable delivery unless durable delivery is actually implemented.

If at-least-once delivery is later required, define:

- persistence
- retry policy
- idempotency
- dead-letter handling

Do not pretend an in-memory event callback provides those guarantees.

An observation event reports a completed occurrence; subscribers cannot retroactively change its outcome. Use explicit registration and deterministic priority where ordering matters. Log and contain listener failures where technically possible. If a callback must veto or alter an operation, model it as a synchronous hook or service contract rather than a post-operation event. Keep event delivery and filter semantics distinct.

## Data Ownership

Every table and persistent data set must have a clear owner.

Core owns Core data.

A Module owns its Module data.

A Module must not directly modify another Module's private tables.

Cross-Module data access must go through an explicit public contract unless a relationship has deliberately been defined as shared infrastructure.

Prefer namespaced table names or PostgreSQL schemas where they improve clarity.

Do not force each Module into its own database.

Do not create a database per Module unless actual isolation requirements justify it.

Avoid one universal Entity-Attribute-Value table for all Module data.

Use normal typed relational modeling for structured data.

Dynamic fields may be implemented as an optional capability when actual requirements need them.

Enforce boundaries where possible: external executable Modules should use authorized public data services or restricted module-specific database identities and schemas, never the Core application's owner credentials. Migration execution should enforce the intended scope. Treat supplied SQL as trusted privileged content unless an actually restricted mechanism is implemented. An in-process Go Module with access to a shared connection is trusted, not sandboxed. Document who owns backups, retention, cross-module references and deletion dependencies.

## Migrations

Core owns Core migrations.

Each Module owns its own migrations.

Migrations must be:

- versioned
- ordered
- immutable after release where practical
- recorded in migration history
- validated before execution
- tied to Module identity
- tied to Module version where useful

Migration execution order must respect Module dependencies.

Never assume every migration is safely reversible.

A "down" migration should only exist when it can actually restore the previous state safely.

Before destructive or large migrations, support appropriate preflight checks.

Major upgrades should be able to require a verified backup.

Do not automatically delete Module tables when disabling a Module.

Do not automatically delete Module tables merely because a Module package disappears unexpectedly.

Maintain an owner + migration version + checksum history, serialize schema mutations (e.g. PostgreSQL advisory lock where appropriate), and verify checksum before execution. Use transactions where the chosen database operations support them; explicitly handle operations that cannot run inside a transaction. Record rollback safety (safe / conditional / unsupported) for each released migration. Plan and validate destructive or non-transactional migrations before execution. Never mutate the historical files to hide a checksum mismatch.

## Themes

Theme is the only visual package type.

Themes control presentation.

Themes must not contain application business logic.

Themes may define:

- colors
- typography
- spacing
- component appearance
- layouts
- logos
- icons
- branding
- light mode
- dark mode
- CSS
- static assets
- safe template overrides explicitly permitted by Core

Themes must not:

- alter authorization
- modify database schema
- register business APIs
- execute server-side business operations
- override protected Admin security behavior
- bypass Module boundaries

Themes must be independently installable at runtime without recompiling the Go binary.

Therefore, runtime Themes must use runtime-readable formats.

Do not require templ-generated Go code in runtime Themes.

Built-in UI may use compiled Go UI technology if desired.

Runtime Theme packages should primarily use declarative content:

- manifest
- CSS
- design tokens
- images/assets
- permitted runtime HTML templates

Keep executable theme behavior to an absolute minimum.

### Theme inheritance and customization

A child theme is a normal Theme package, not a third package type. Support a declarative optional parent relationship when required: validate parent identity and version, reject cycles, resolve assets/tokens deterministically from child to parent to embedded default, and refuse removal of a required parent. Start with one parent level. Store administrator customizations (logo, branding, allowed token overrides) separately from immutable package files so updates do not erase them. Define validated override precedence and preserve the ability to reset changes. Keep Admin on its embedded trusted presentation by default.

Initial Theme API should allow declarative tokens, CSS and approved local assets only. Runtime template overrides are a separate optional capability for explicitly trusted themes and allow-listed template slots, not a mandatory Theme API 1.0 feature. If enabled, missing allowed templates fall back through child → parent → built-in. Reject unknown overrides and untrusted executable content. Validate tokens according to their CSS value type, restrict URL-bearing values and external asset loads, and enforce appropriate CSP. A theme preview must never bypass permission or trust rules. Log invalid active theme failures with rate limiting and show a useful Admin warning.

## Theme Manifest

A Theme must include a validated manifest.

Conceptually:

```yaml
manifest_version: 1

id: com.example.theme
name: Theme Name
version: 1.0.0
type: theme

description: ""

parent: null

publisher:
  name: ""
  license: ""

compatibility:
  core: ">=1.0.0 <2.0.0"
  theme_api: ">=1.0.0 <2.0.0"

appearance:
  variants:
    - light
    - dark

assets:
  stylesheets: []
  images: []

tokens:
  file: tokens.json

templates:
  allowed_overrides: []
```

The exact schema must be designed and versioned before implementation.

Theme packages and Module packages should share common package infrastructure where practical, while retaining different validation schemas.

## Runtime Templating

Distinguish built-in UI from runtime-installed Theme templates.

For built-in trusted UI:

Either html/template or a compile-time Go UI generator may be used.

For optional runtime-installed Theme templates (not permitted in the initial declarative Theme API unless explicitly designed and approved):

Prefer html/template or another deliberately selected runtime template format.

Treat Theme template authors as trusted unless a restricted declarative template language is deliberately implemented.

Do not claim that HTML escaping makes arbitrary template code safe.

Restrict the template function map.

Do not expose:

- arbitrary file reads
- shell commands
- unrestricted network calls
- database handles
- arbitrary service lookup
- secrets

to Theme templates.

Template execution receives prepared view models, not unrestricted application objects.

Avoid passing database models directly when doing so exposes internal fields unnecessarily.

## Frontend Contributions From External Modules

External Module frontend extensibility requires special care.

Do not solve it by allowing an external Module to inject arbitrary JavaScript into every application page.

Use a tiered model.

Preferred level:

Declarative contributions.

Examples:

- navigation metadata
- page metadata
- form schemas
- table column schemas
- action descriptors
- dashboard/widget descriptors
- typed view-model and static asset descriptors rendered by Core (no arbitrary HTML in declarative contributions)

Second level:

Server-rendered Module pages.

Core may proxy or render a Module-owned page inside a controlled application shell.

Third level:

Isolated rich frontend.

If a Module genuinely requires its own complex client application, isolate it deliberately.

Potential mechanisms include:

- a separate origin with explicitly configured cross-origin communication
- iframe with a minimal sandbox policy and narrowly defined message contracts
- a restrictive Content Security Policy (CSP) as defense in depth

A route namespace alone is not browser isolation. Do not treat CSP alone as a sandbox. Never embed raw HTML fragments or scripts from an untrusted Module into the privileged application or Admin origin. If trusted HTML rendering is needed, explicitly approve that execution trust level and validate rendering contracts; use prepared view models and trusted templates by default.

Do not expose the main application's privileged JavaScript context without a documented trust decision.

Do not design a complex microfrontend framework until actual requirements prove it necessary.

## Shared User Interface

Core owns a common UI system.

It should provide reusable patterns for:

- page layouts
- navigation
- breadcrumbs
- forms
- form validation
- tables
- pagination
- filters
- search controls
- buttons
- alerts
- notifications
- dialogs
- tabs
- status displays
- loading states
- empty states
- error states

Modules should use these shared patterns.

Do not allow every Module to invent an independent design language.

Keep styling controlled through design tokens and Theme variables.

Favor practical administrative and application interfaces.

Avoid:

- gratuitous gradients
- excessive rounded cards
- glowing UI
- decorative animation
- fake statistics
- excessive whitespace
- visual noise

Accessibility must be part of component design.

## Shared Platform Capabilities

These capabilities belong within Core/Admin or an ordinary Module when required. They are NOT new installable package categories. Establish their minimum contracts only when there is a concrete need.

- Internationalization and localization: design stable translation keys; use locale-aware formatting, UTC storage for timestamps where appropriate, IANA time zones, fallback language, and Module-owned translation resources. Preserve real time semantics. Support accessible responsive interfaces.
- File management: scope access by owner, validate upload sizes and formats, separate public assets from protected files, use safe names and paths, authorize each download, and define retention, quota and malware scanning policy when justified.
- Notifications: use one permission-aware notification contract and delivery history where needed; optional channels can be ordinary Modules. Do not expose private content to unintended recipients. Define delivery failure and user preference behavior.
- Global search: use owner-registered searchable records and enforce the same authorization on search results, suggestions and counts as on underlying resources. Start with database search if sufficient.
- Dashboards and widgets: register typed widgets and layout contributions via the Module SDK; support user preferences when requested. Display only real data and enforce permissions on every widget query.
- Feature flags: optional, explicitly scoped and audited; flags must never override authorization.
- Multi-tenancy: not required by default. If requested, define tenant identity, tenant isolation, shared resources and tenant-scoped permissions before schema and API design.
- High availability: optional. If required, design shared sessions, coordinated migrations, distributed locks, singleton job handling, consistent package state and node rollout. Do not claim that multiple instances are safe without testing those properties.

## Package Format

Use one shared package-management subsystem.

It understands exactly two package types:

Module
Theme

Do not create independent installers for different Module subtypes.

A package should be a deterministic archive format.

Conceptually:

package/
  manifest.yaml
  checksums.json
  signature/
  LICENSE
  CHANGELOG.md
  README.md
  ...

A Module package may additionally contain:

bin/
migrations/
assets/
schemas/

A Theme package may contain:

templates/
styles/
tokens/
assets/

Package validation occurs before installation.

Validate at minimum:

- archive structure
- path safety
- manifest schema
- package type
- identity
- version
- compatibility
- checksums
- executable location where applicable
- architecture/OS where applicable
- dependencies

Never extract archive paths outside the intended installation directory.

Do not execute package code as part of metadata inspection.

Use size and entry-count limits, reject unsafe links and special files, and verify package contents against authenticated metadata before executing any code. Reject duplicate archive paths, absolute paths and paths escaping the package directory. Install into a staging directory with restricted permissions, verify immutable artifacts again before launch, and only publish the new package after validation. Prevent partially extracted packages from becoming active. Checksum verification alone is integrity checking, not proof of publisher authenticity; establish publisher trust through a trusted distribution or signature policy.

## Package Sources

Do not make a public marketplace a prerequisite.

Support a simple progression.

First priority:

- local package installation
- manually configured trusted directory
- offline package installation

Optional later:

- authenticated internal package repository
- official repository
- approved third-party repository

Repository support must use the same package format.

Do not implement dependency fetching from arbitrary Internet locations by default.

Air-gapped operation should remain possible if it is a product requirement.

For approved package sources, define repository authentication, trusted publisher metadata, package version availability and an explicit update policy. Optional release channels (Stable, Beta, Development) must not silently cross major version or policy boundaries. Resolve and show a complete dependency/update plan before mutating state. Support pinned versions and local/offline archives. Do not hardwire public marketplace access or automatic Internet downloads.

## Package Integrity And Trust

Package identity and package trust are separate questions.

Track:

- package ID
- publisher
- checksum
- signature status where implemented
- installation source

At minimum, verify cryptographic checksums for installed executable artifacts.

If publisher signatures are implemented:

- define the trust store
- define key rotation
- define revocation
- define policy for unsigned packages

Do not create homemade cryptographic signing algorithms.

Use established cryptographic libraries and formats.

Admin must clearly show the trust status of a package.

Expose clear trust status in Admin, such as built-in, verified against trusted publisher metadata, unverified, or modified. A matching checksum from the same untrusted package is not publisher verification. Reject modified artifacts and reject unverified code unless the explicit trust policy permits it following authorized review. Local trusted directory installation can be the first supported path; signed archives and repositories can follow without adding another package type.

## Configuration

Separate configuration scopes.

Conceptually:

compiled defaults
    ->
deployment configuration
    ->
environment overrides
    ->
permitted Admin-managed configuration
    ->
Module configuration
    ->
user preferences

Do not allow lower-trust configuration to override deployment-enforced security policy.

Define precedence explicitly.

Core configuration should use typed Go structures.

Validate configuration before startup.

Modules must own their configuration namespaces.

Do not create one unstructured global map shared by every Module.

Module configuration schemas should support:

- types
- required fields
- defaults
- validation
- secret markers
- restart requirements
- descriptions

Never return stored secrets back to Admin forms in plaintext.

Prefer secret references for externally managed secrets where required.

Use namespaced settings with a versioned schema and default/required-value validation. Where useful, render Admin forms from schema-supported types, labels, descriptions, secret markers and validation constraints. Keep executable settings changes inside authorized service operations. An override set by deployment security policy remains enforced regardless of database or user preference.

## Sessions and API Tokens

Sessions are mandatory Core functionality for authenticated browser users.

Use cryptographically random opaque session identifiers (e.g. 32 random bytes), store only their cryptographic digests where feasible, and use a server-side revocable session store by default. Configure Secure, HttpOnly and appropriate SameSite cookies in production, with narrowly scoped domain/path. Prefer a database-backed store initially rather than introducing an external cache requirement.

Define:
- absolute lifetime and configurable idle timeout
- session rotation at authentication and privilege changes
- logout and immediate server-side invalidation
- CSRF protection for state-changing browser requests
- revocation of a single session or all sessions for an account
- policy for account suspension, password reset and permission changes
- recent authentication for critical administrative operations
- minimal, privacy-aware session metadata and cleanup

Do not store session secrets in logs, URLs, frontend storage or responses beyond the secure cookie. Validate authorization against current account state; stale session claims must not indefinitely preserve revoked permissions.

### Service accounts and API tokens
When non-interactive API access is required, provide separate service-account identities with no interactive login by default. Use explicit ownership, minimal roles/scopes, expiration, revocation, rotation, last-use metadata and audit events. Human API tokens are optional and cannot exceed the issuing account's current authorized scope.

Generate high-entropy tokens and store non-recoverable token digests where feasible. Show the full secret only on creation; never return it again from management APIs. Support overlapping rotation only under documented policy. Revocation and expiry must be enforced. Restrict token creation and role assignment, and audit changes. Separate API credentials from Module RPC authentication.

Do not add an OAuth authorization server or independent token ecosystem without a real product requirement.

## Audit Logging

Technical logs and audit logs are different.

Technical logs explain system behavior.

Audit logs record security- or administration-relevant actions.

Audit entries should record relevant information such as:

- timestamp
- actor
- action
- target
- outcome
- source/session
- correlation ID
- changed fields where safe

Audit logs must not contain:

- passwords
- session secrets
- API token plaintext
- private signing keys

Record important Module and Theme lifecycle changes.

Examples:

- install
- update
- enable
- disable
- uninstall
- configuration change
- permission change

Define retention according to actual deployment requirements.

## Logging

Use structured logging.

Default to Go log/slog unless a requirement justifies another logging framework.

Include consistent fields where relevant:

component
module_id
request_id
correlation_id
user_id
operation

External Module stdout/stderr should be captured or redirected through controlled logging infrastructure.

Prevent Modules from spoofing Core log fields if those fields have security significance.

Do not expose sensitive environment data in diagnostic logs.

## Health

Separate process liveness from readiness and dependency health.

Core should expose machine-readable health endpoints where appropriate.

Examples conceptually:

/healthz
/readyz

Do not expose sensitive diagnostic data publicly.

Admin may show detailed system health to authorized users.

Module health must be distinguishable from Core health.

One optional unhealthy Module should not necessarily make the entire platform process unhealthy.

Define required versus optional dependencies clearly.

Use liveness for process health and readiness for the availability of mandatory dependencies (e.g. database reachability and compatible Core migration state). Optional Module health is reported separately and must not automatically fail readiness. If Core migrations are pending, refuse normal serving or use an explicit controlled maintenance policy with actionable guidance. On graceful shutdown: stop accepting requests, drain bounded in-flight work, stop Modules in reverse dependency order, stop background workers, and close storage resources.

## Background Work

Do not introduce a separate queue service by default.

For simple scheduled or asynchronous work, use controlled Go worker infrastructure if persistence guarantees are not required.

Every background operation must define:

- owner
- cancellation
- timeout
- concurrency behavior
- shutdown behavior
- error handling

Avoid unmanaged goroutines.

If persisted jobs are later required, define:

- storage
- claim/lease behavior
- retries
- duplicate execution semantics
- idempotency

Only introduce an external queue when its properties are actually required.

## Security

Security is part of the architecture, not a final phase.

Apply:

- deny by default
- least privilege
- server-side authorization
- input validation
- safe output rendering
- CSRF protection for browser state changes
- secure cookies
- secure password storage
- appropriate rate limiting
- safe file upload handling
- SSRF controls where outbound requests exist
- SQL parameterization
- CSP
- dependency vulnerability scanning
- secure secret handling

Do not implement custom cryptography.

Do not pass unrestricted Core service objects into Modules.

Do not give External Modules direct access to Core database credentials by default.

Do not give Theme code access to secrets.

Explicitly document trust boundaries.

Define a concrete security baseline for the deployment: secure browser cookies, CSRF protections, login throttling, parameterized SQL, context-aware escaping, restrictive CSP, suitable response headers (e.g. nosniff, Referrer-Policy and frame-ancestors), bounded request bodies, safe upload/extraction and secure secret treatment. Adapt CSP only for actual authorized functionality, such as deliberately isolated frames. Record security assumptions in docs/security/trust-model.md. Do not use blanket bypasses to fix UI compatibility.

## Trust Model

Define at least these trust classes internally:

Core/Admin
Built-in Module
Trusted External Module
Theme

If support for untrusted executable Modules becomes a requirement, introduce a separate restricted execution policy.

Do not assume an arbitrary downloaded executable is safe because:

- it has a manifest
- it uses RPC
- it is a subprocess
- it has a namespace

Those mechanisms organize integration.

They do not by themselves sandbox malicious code.

## Updates

Core updates, Module updates, and Theme updates must be distinguishable.

Before an update:

- verify package
- verify target identity
- verify compatibility
- inspect dependencies
- inspect migration requirements
- determine restart requirements
- perform configured backup/preflight policy

Use staged update behavior where practical.

For an External Module:

- stop old process
- retain old package
- install new package
- validate
- apply safe required migrations
- start new process
- perform health check

If health validation fails, attempt a controlled recovery.

Do not claim automatic rollback is always possible after database schema changes.

Treat updates as durable, serialized maintenance operations. Perform a dry-run plan including compatibility, dependency changes, supported OS/architecture, free disk space, affected routes/jobs, required downtime and migration/backup needs. Stage packages with immutable versioned directories and switch active references only at a safe commit point. Persist checkpoints and reconcile after interruptions, failed downloads or service crashes. Do not imply that filesystem, database and process changes are one atomic transaction; define compensating actions and restart/recovery behavior. Verify readiness, authentication, critical authorization, schema and Module health after activation. Stop repeated automatic retries and report actionable failures.

## Rollback and Recovery

Code rollback and data rollback are separate concerns.

Keep previous executable/package artifacts where policy permits.

A Module package rollback may restore old code.

It must not automatically assume that the database can be downgraded.

Every migration must document whether rollback is:

- safe
- conditionally safe
- unsupported

Provide a recovery mode.

Recovery mode should start the minimum trusted platform needed for administration and diagnostics.

Recovery mode should be able to:

- prevent optional External Modules from starting
- use built-in Admin presentation
- inspect failed Modules
- disable a Module
- inspect logs
- inspect migration state
- restore configuration where supported

Recovery must not silently bypass authentication in normal remote operation.

## Backup, Restore and Disaster Recovery

Define a documented, reproducible backup and restore strategy even for the smallest installation. The product requirements determine whether a built-in backup UI/scheduler or external operational tooling is necessary.

Cover:
- Core and Module-owned persistent data
- database schema and migration state
- configuration, required key/secret recovery material handled securely
- installed Module and Theme manifests, package versions, lock state and artifacts or verified sources
- user uploads and related file references
- consistency across database and file storage
- retention, encryption, access control, destination, verification and audit
- recovery point and recovery time objectives where specified

Use database-native consistent backup tools or snapshots appropriate to the storage engine. Do not rely on copying live database files. Test restores into an isolated environment, verify schema and package compatibility, and verify authentication, permissions, data integrity and application startup after restore. A backup is not considered proven merely because a file was created. Destructive restore operations require authorization, validated source and explicit confirmation; avoid overwriting the only recovery copy. Document separate code and data rollback limitations.

## Uninstallation

Separate:

Disable
Uninstall package
Delete persistent data

These are three different operations.

Disable:
Module remains installed and data remains.

Uninstall package:
Executable/package files are removed from active installation after dependency checks.

Delete data:
Module-owned persistent data is explicitly destroyed.

Never perform destructive data deletion as a hidden consequence of Disable.

Before uninstalling, check dependent Modules.

Prevent removal when required dependents remain active unless the administrator explicitly resolves the dependency chain.

## Theme Failure Recovery

Core must include a trusted fallback Theme or Admin visual layer.

If the active runtime Theme is:

- missing
- incompatible
- corrupted
- invalid
- failing to parse

the application must fall back safely.

Admin must remain usable.

Record the failure.

Do not enter an endless Theme load loop.

## CLI

Provide a CLI that uses the same management layer as Admin.

Conceptual commands may include:

```sh
app serve
app init
app version
app doctor

app user ...
app role ...
app permission ...

app module list
app module inspect
app module install
app module enable
app module disable
app module update
app module uninstall

app theme list
app theme inspect
app theme install
app theme activate
app theme uninstall

app config validate

app migrate status
app migrate plan
app migrate apply

app recovery
```

Do not implement commands for functionality that does not exist.

CLI output should support a human-readable mode.

Machine-readable JSON output may be added where automation requires it.

Document safe supported recovery commands and explicit production configuration. For example, app serve --recovery starts with no optional Module routes or processes, forces the embedded Admin appearance, displays recovery status, and still requires administrative authentication. Expose account creation and password-reset commands only with privileged local authorization; never print passwords or reset production state implicitly. Commands for uninstall and delete-data remain distinct.

## Repository Structure

Use normal Go conventions.

A reasonable starting structure is:

```text
project/
  cmd/
    app/

  internal/
    bootstrap/
    core/
    admin/
    auth/
    config/
    database/
    modules/
    themes/
    packages/
    events/
    httpserver/
    audit/
    health/

  sdk/
    module/
    contracts/

  protocol/
    module/

  web/
    admin/
    application/
    templates/
    styles/
    assets/

  migrations/
    core/

  themes/
    builtin/

  modules/
    builtin/

  docs/
    architecture/
    development/
    administration/
    security/
    adr/

  tests/

  go.mod
  go.sum
  README.md
  SECURITY.md
  CHANGELOG.md
```

This is a reference structure.

Adapt it when real complexity requires it.

Do not create empty directories merely because they appear in this example.

Use Go's internal package mechanism for private implementation.

Keep public SDK packages outside internal.

Do not create a generic utils package as a dumping ground.

## Runtime File Layout

Source layout and runtime data layout are different concerns.

A native Linux deployment may conceptually use:

```text
/etc/<app>/
    configuration

/var/lib/<app>/
    modules/
    themes/
    packages/
    uploads/
    data/

/var/cache/<app>/

/var/log/<app>/

/run/<app>/
```

Do not hardcode these paths into architecture APIs.

Make platform-specific deployment paths configurable.

External Module executables must not be writable by unauthorized application users.

Container deployments may map equivalent persistent volumes rather than using the exact Linux paths.

## Versioning

Version independently:

Core
Module API/SDK
External Module RPC protocol
Module packages
Theme API
Theme packages
manifest schemas
public HTTP API
public event schemas
configuration schemas

Do not use one version number as a substitute for all compatibility dimensions.

Use semantic versioning or an explicitly documented equivalent.

For public Go SDK packages, respect Go module compatibility conventions.

Breaking public SDK changes require a new major contract version.

Do not break compatible Modules casually.

## Go Engineering Rules

Write idiomatic Go.

Prefer:

- small packages
- small interfaces
- explicit dependencies
- composition
- straightforward constructors
- context propagation
- explicit error handling
- bounded concurrency
- graceful shutdown

Avoid:

- dependency injection frameworks without a compelling reason
- hidden global containers
- magic reflection-based registration
- uncontrolled init() side effects
- circular imports
- giant interfaces
- god structs
- unnecessary generics
- unnecessary abstraction layers
- panic for normal error handling

Use interfaces at boundaries where variation is real.

Do not create an interface for every concrete type.

Accept interfaces where useful.

Return concrete types where useful.

Follow standard Go formatting and static analysis.

## Database Engineering

Prefer explicit SQL.

Use transactions deliberately.

Use parameterized queries.

Define transaction ownership.

Do not let repository abstractions hide transaction boundaries so completely that correctness becomes unclear.

Avoid generic repository patterns that add no meaningful value.

Keep query code close to the owning Core component or Module.

If SQL code generation is introduced, justify it based on project size and maintenance value.

Do not pretend database portability is free.

If PostgreSQL is selected, design deliberately for PostgreSQL.

## Frontend Engineering

Start server-rendered.

Use progressive enhancement.

Do not add a full SPA framework by default.

Use HTMX where it genuinely simplifies partial-page interactions.

Use ordinary browser APIs where they are sufficient.

Do not put essential authorization or business rules into JavaScript.

Bundle frontend assets locally.

Do not require an Internet CDN in production.

A SPA may later be introduced for a specific interface if complexity justifies it.

Do not convert the entire architecture simply because one page needs rich client behavior.

## Build

Pin the supported Go toolchain range.

Maintain:

go.mod
go.sum

Build a predictable main executable.

Use embed.FS for trusted built-in assets where appropriate.

External runtime Modules and runtime Themes must remain outside the main binary.

Build metadata should include:

- version
- commit
- build time where useful
- supported Module API version
- supported RPC protocol versions

Do not require a Go compiler on production systems merely to install a prebuilt External Module.

## Distribution

Support simple deployment first.

Recommended initial targets:

- Linux binary
- systemd
- container image
- Docker Compose where database orchestration is useful

Do not require Kubernetes.

Release artifacts should include relevant:

- checksums
- signatures where implemented
- SBOM
- release notes
- migration notes
- compatibility notes

Normal runtime operation should work without Internet access unless an enabled Module explicitly requires external connectivity.

## Git, CI/CD and Release Engineering

Use Git as the source of truth for source code, public contracts, schemas, tests, migration files, configuration templates and operational documentation. Begin with a single repository when practical. Allow independently distributed Modules and Themes to have separate repositories and independent release versions.

Use a documented branching and review strategy, protected default branch where feasible, meaningful commit messages (Conventional Commits are recommended), pull requests, ownership and changelog conventions. Never overwrite unrelated changes or rewrite shared history without explicit authorization. Do not commit credentials, private keys, live data or local runtime state.

Maintain README.md, CONTRIBUTING.md, SECURITY.md, CHANGELOG.md, AGENTS.md and CLAUDE.md where appropriate. Keep agent instructions aligned with architecture and product requirements; avoid duplicate inconsistent rules.

CI should verify pinned toolchains and dependencies, formatting, go vet, go test, race tests where supported, vulnerability scanning (e.g. govulncheck), protocol/SDK compatibility, manifests, migrations and architecture boundaries. Check that public SDKs do not depend on private internal packages and that Modules do not import other modules' private implementation. Test the deployment artifact, record source revision, publish checksums and SBOMs, sign release artifacts when required by publisher trust policy, and document upgrade/rollback constraints.

Release Core, Module and Theme versions according to documented compatibility policy. Build reproducible offline bundles where required; include runtime artifacts and verified dependencies. CI must not silently deploy, mutate production or rotate production credentials without an explicitly configured deployment workflow. Never claim tests were run or releases published without verified evidence.

## Testing

Testing must validate architectural boundaries, not just functions.

Use:

go test ./...
go vet ./...

Use race testing where appropriate.

Use vulnerability scanning in CI.

Test Core independently of optional Modules.

Required architectural test categories should include relevant tests for:

- Core startup
- Admin authentication
- authorization
- permission denial
- first installation
- Module manifest validation
- Theme manifest validation
- dependency ordering
- circular dependency rejection
- incompatible Module rejection
- route collision rejection
- permission collision rejection
- Module enable
- Module disable
- Module crash
- Module restart behavior
- external RPC protocol mismatch
- Module migration ordering
- Theme activation
- invalid Theme fallback
- package path traversal protection
- package checksum failure
- safe uninstall behavior
- data preservation after Disable
- recovery mode
- graceful shutdown

External Module protocol definitions should have compatibility tests.

Public SDK interfaces should have contract tests.

Do not claim functionality is production-ready solely because unit tests pass.

Also verify first-run concurrency, credential hashing and recovery, account enumeration resistance, CSRF, session fixation prevention, session revocation, current authorization after permission changes, last-administrator protection, invitation/token expiry and reuse rejection, external identity mapping, secure redirect validation, API token scope, Module RPC authorization and browser isolation. Verify failed and interrupted package operations, concurrent maintenance locks, backup restoration in an isolated environment, and dependency-aware recovery.

Minimum security and lifecycle tests should run without invented business Modules. Use narrow technical fixtures to prove contracts where necessary. Test accessibility and keyboard navigation of login, account and administration pages. Test offline startup if required and verify no unapproved network calls.

Add a test matrix for each development stage. Use Go formatting, go vet, go test, go test -race where feasible and govulncheck. Database integration tests should use a real dedicated PostgreSQL database when that stack is selected (e.g. APP_TEST_DATABASE_URL); never point tests at production. Explicitly report skipped database tests instead of claiming integration validation. Include duplicate/reserved IDs, route pattern collisions and disabled routes, dependency tie ordering, illegal lifecycle transitions, migrations with checksum and lock conflicts, child-theme resolution/cycles, invalid tokens, settings validation, typed region/filter order and errors, and recovery without optional Modules.

## Documentation

Maintain architecture documentation alongside source code.

Document:

- overall architecture
- Core responsibilities
- Admin responsibilities
- Module model
- built-in versus external Modules
- Module SDK
- external RPC protocol
- Module lifecycle
- Theme model
- Theme lifecycle
- package format
- dependency rules
- data ownership
- migrations
- permissions
- routing
- navigation
- hooks/events
- security boundaries
- configuration
- updates
- rollback limitations
- recovery
- deployment

Use Architecture Decision Records for important choices.

Each ADR should explain:

- context
- decision
- alternatives
- consequences

Documentation must describe what actually exists.

Do not document aspirational functionality as implemented functionality.

## Development Order

Build the platform in a controlled order.

Do not begin by implementing a large Module ecosystem.

Stage A: requirements

Define:

- target product
- deployment environment
- security requirements
- user types
- expected scale
- operational requirements
- offline requirements
- backup requirements

Stage B: architecture decisions

Decide:

- database
- HTTP architecture
- frontend approach
- configuration format
- authentication approach
- migration system
- external Module protocol
- packaging format

Record significant decisions.

Stage C: minimal Core

Establish only:

- bootstrap
- configuration
- logging
- HTTP service
- database connectivity
- migrations
- graceful shutdown

Stage D: identity and Admin

Establish:

- secure first-run local administrator and recovery
- local authentication, credential changes and account recovery
- session creation, rotation and revocation
- users, groups, roles and permissions
- protected personal account settings
- protected /admin
- settings
- system information
- health

Stage E: Module foundation

Establish:

- Module identity
- Module manifest schema
- Module registry
- built-in Module registration
- dependency graph
- lifecycle states
- permission contribution
- route contribution
- navigation contribution
- configuration contribution

Stage F: external Modules (only when the requirements require independent executable Module installation)

Only after the internal Module contracts are stable enough:

- define RPC protocol
- implement Module supervisor
- implement handshake
- implement compatibility negotiation
- implement health
- implement lifecycle
- implement package validation
- implement process failure recovery

Stage G: Themes

Establish:

- built-in fallback appearance
- Theme manifest
- runtime Theme loading
- CSS/design token system
- template override policy
- Theme validation
- Admin Theme management
- failure fallback

Stage H: package management (archive/update automation when required; local reviewed packages may be the initial installation mechanism)

Establish:

- package format
- safe extraction
- checksums
- install
- update
- uninstall
- dependency validation
- audit trail

Stage I: operations

Add only what requirements need:

- backups
- restore
- scheduler
- persisted jobs
- advanced diagnostics
- repository sources
- signing
- offline package repositories

Stage J: product functionality

Only now add real business Modules defined by the actual product specification.

Do not create demonstration business Modules simply to make the architecture look complete.

The initial minimum viable foundation is A–E plus G; stage F, advanced H and I capabilities are implemented as justified. Design contracts with independent executable Modules in mind, but never claim runtime installation is available if only built-ins exist. Use the identities and approval rules from Project Context. Stage transitions are based on verified acceptance checks, not a fixed calendar. Test-only contract fixtures are allowed and expected; invented production Modules are not.

At the end of each stage, report:
```text
Stage:
Built and verified:
Files changed:
Commands run and results:
Tests skipped or not run (why):
Deferred capabilities (why):
Open questions:
Next stage proposal:
```
Wait for owner approval before beginning the next stage unless the owner explicitly authorized continuous execution. Do not repeat an unchanged failing command or enter an indefinite retry loop. Identify the blocker, evaluate the smallest safe alternative, and report when work is blocked.

## Minimum Viable Foundation

The first usable platform does not need every feature described above.

The minimum foundation should normally include:

Core:
- configuration
- HTTP
- database
- local authentication, login/logout and secure account recovery
- centralized users, groups, roles and permissions
- revocable sessions
- a documented backup and recovery procedure
- module registry
- theme registry
- logging
- audit basics
- health
- migrations

Admin:
- secure first administrator setup
- protected login and logout
- users and groups
- roles/permissions
- account state and session revocation
- settings
- Module list/state
- Theme selection
- health

Modules:
- manifest
- registration
- enable/disable
- dependencies
- route/navigation/permission registration

Themes:
- built-in fallback
- runtime loading
- design tokens/CSS
- basic validation

Everything else is added because requirements justify it.

## Architectural Acceptance Criteria

The architecture is acceptable only if the following statements are true.

Core can boot without optional business Modules.

Admin can operate without optional business Modules.

Admin cannot depend on an externally installed Theme to remain usable.

There are only two independently installable package types:
Module and Theme.

There is no separate plugin system.

There is no separate extension system.

There is no separate integration system.

There is no separate provider package system.

Functional capabilities are Modules.

Visual packages are Themes.

A Module can extend another Module through documented contracts.

A Module cannot silently depend on another Module's private implementation.

Built-in Go Modules are understood to require a new binary build when new Go code is introduced.

When independent executable Module installation is required, compatible External Modules can be installed through the supported external Module protocol without rebuilding Core. The minimum foundation may ship with built-in Modules only, and must accurately disclose that limitation.

Go's native plugin mechanism is not required for ordinary external Modules.

External Module process isolation is not falsely described as a complete security sandbox.

Core-owned data and Module-owned data have explicit ownership.

Modules own their migrations.

Disabling a Module does not implicitly delete its data.

Uninstalling a package and deleting its data are separate operations.

Module dependencies are explicit.

Circular required dependencies are rejected.

Public extension contracts are versioned.

Runtime Themes do not require recompiling the Go application.

Themes do not control authorization or business logic.

A broken Theme cannot prevent access to essential Admin recovery functionality.

Admin and CLI reuse the same management logic.

Package installation validates manifests and integrity before execution; when archive packages are supported, archive safety is checked before extraction and activation.

Compatibility is checked before Module activation.

Rollback documentation does not falsely imply every database migration is reversible.

The system does not require unnecessary external infrastructure.

New business functionality can be introduced without routine modification of Core source code.

The architecture remains understandable by a Go engineer without needing knowledge of a large custom framework.

Additional mandatory acceptance checks:
- Local login, logout, secure credential recovery, user/group/role management and session revocation operate without optional Modules.
- No Module can create a parallel identity or authorization system or bypass permission checks.
- User identity, service identity and Module execution identity are distinguishable.
- First-run setup cannot be re-entered on an initialized system, and the final usable local administrative identity is protected.
- Supported package operations are serialized, audited and recoverable after interruption; invalid contributions do not become active.
- A tested recovery procedure exists for credentials, configuration, packages and persistent data.
- The Admin UI shows real operational state and only supported actions.
- The repository contains explicit architecture, test, release and compatibility rules; optional capabilities are not marked as implemented before validation.

## Strict Anti-overengineering Rules

Do not introduce a concept because its name sounds architecturally sophisticated.

Do not create:

PluginManager
ExtensionManager
IntegrationManager
ProviderManager
ProfileManager

in addition to ModuleManager.

Do not create multiple package formats.

Do not create separate dependency systems.

Do not create separate lifecycle engines.

Modules use the Module system.

Themes use the Theme system.

Both use the shared package-management foundation.

Do not create abstraction layers before there are at least real responsibilities that justify them.

Do not optimize for hypothetical millions of Modules.

Do not build a public marketplace before local package management works correctly.

Do not build remote distributed Modules before local external Modules work correctly.

Do not build untrusted code execution before trusted extensions work correctly.

Do not build a generic workflow engine unless the product actually needs workflows.

Do not build a generic entity framework unless the product actually needs one.

Do not build a generic event broker if ordinary Go calls solve the problem.

Do not build a SPA because it is fashionable.

Do not create a framework inside the framework.

## Working Method For A New Project

When this architecture prompt is used in a new repository:

First inspect the repository.

If it is empty, establish requirements before creating code.

If code already exists:

- inspect architecture
- inspect go.mod
- inspect current packages
- inspect database choices
- inspect migrations
- inspect authentication
- inspect frontend
- inspect tests
- inspect deployment files
- inspect Git status

Do not overwrite existing work blindly.

Before implementing a major architectural component:

- state the requirement
- state the simplest design satisfying it
- identify trust boundaries
- identify public contracts
- identify persistent data ownership
- identify failure behavior
- identify compatibility implications
- identify tests

If uncertainty materially affects architecture, document the uncertainty rather than inventing a requirement.

Prefer incremental evolution over rewriting working systems without justification.

Before each major component, record the requirement, simplest design, trust boundary, public contract, data owner, failure behavior, test plan and compatibility impact in a short design note. Maintain explicit acceptance criteria, a prioritized backlog and ADRs for material deviations. Do not add a sample product to prove architecture: use narrowly scoped test-only fixtures or the actual specified business requirements.

## Technical References and Decision Records

Consult the relevant primary documentation for the actually selected versions rather than assuming these sources prescribe the entire proposed architecture:
- Go documentation: https://go.dev/doc/
- Go module reference: https://go.dev/ref/mod
- Go HTTP: https://pkg.go.dev/net/http
- Go plugin limitations: https://pkg.go.dev/plugin
- Go runtime HTML templates: https://pkg.go.dev/html/template
- Go embedded assets: https://pkg.go.dev/embed
- HashiCorp go-plugin: https://github.com/hashicorp/go-plugin
- Terraform plugin architecture: https://developer.hashicorp.com/terraform/plugin/how-terraform-works
- Caddy extension architecture: https://caddyserver.com/docs/extending-caddy
- Drupal development: https://www.drupal.org/docs/develop
- WordPress plugins and themes: https://developer.wordpress.org/plugins/ and https://developer.wordpress.org/themes/
- NetBox plugin development: https://netbox.readthedocs.io/en/stable/plugins/development/
- OWASP Application Security Verification Standard: https://owasp.org/www-project-application-security-verification-standard/
- OWASP Authentication and Session Management Cheat Sheets: https://cheatsheetseries.owasp.org/
- WCAG: https://www.w3.org/WAI/standards-guidelines/wcag/

They are references for implementation decisions, not requirements to reproduce those products. Validate supported versions and licenses. State default technology choices as recommendations unless fixed by the actual project. Record unresolved topics and high-impact trade-offs in ADRs; do not claim a contract, tool, feature or deployment exists before it is implemented.

## Final Rule

The platform has four architectural parts:

CORE
ADMIN
MODULES
THEMES

Keep that model intact.

Core is the foundation.

Admin is the trusted control plane.

Modules contain functionality.

Themes contain presentation.

Everything else is an implementation detail inside one of those four areas.

Build the smallest useful foundation first.

Make boundaries explicit.

Make public contracts stable.

Keep runtime extension mechanisms controlled.

Keep security claims technically accurate.

Keep operations understandable.

Allow the platform to grow through Modules and Themes without turning Core into the application itself.

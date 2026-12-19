# Universal Go Platform Architecture — Master Blueprint v5.1

Complete software architecture and engineering recipe for a modular Go platform: Core, Backend, Frontend, API, Admin, Modules, Integrations, Themes, Data, Security and Operations.

Status: reference blueprint, not an implemented product. The logical architecture, technical layers, deployment units and installable package types are distinct concepts. Version 5.1 adds a PostgreSQL reference data model and SQL/ER diagram requirements to the v5.0 standalone-first deployment, measurable scaling, explicit operational limits, secure release and lifecycle engineering. Requirements are not evidence of implementation.

You are acting as a principal software architect and senior Go engineer.

Your task is to design a new modular web application foundation from scratch.

This is an architecture recipe, not a request to build a specific product.

Do not invent business functionality.

Do not create example business modules, demonstration products, fictional integrations, fake dashboards, placeholder features, or sample domain models unless explicitly requested by the actual product specification.

The purpose of this architecture is to create a reusable web-based foundation that can later be extended without modifying the core for every new feature.

The architecture must remain deliberately simple.

There are exactly four primary ownership areas (not four mandatory deployment services):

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

All functional extensions belong to Modules. Integrations are first-class architectural capabilities implemented as Modules or private adapters within their owning Module; they are not a third installable package type.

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
| Deployment | | Standalone: one active Go Core instance, PostgreSQL, persistent local storage, native Linux/systemd or container/Compose; no required cloud service |
| Scaling and availability | | Vertical scaling first; bounded internal concurrency; multi-instance and HA out of scope unless explicitly requested |
| Workload and capacity | | Define request rate, concurrency, dataset growth, file sizes, background work and integration load; measure rather than promise capacity |
| Performance and resource budget | | Establish project-specific latency, throughput, CPU, RAM, disk and database limits on named hardware |
| Recovery objectives | | Agree RPO/RTO, acceptable downtime and maintenance windows before production release |
| Supported environments | | Linux amd64 initially; arm64 and other targets only after artifact and runtime verification |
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


## Architecture Constitution — System Model and Design Rules

This blueprint combines the documentation discipline of arc42 and C4, the extension boundaries of Backstage and Terraform, contract-oriented HTTP API design, secure development practices and measurable operational quality. It is an original synthesis for a Go web platform, not a clone of any reference product. Apply the rules proportionately to the actual product and deployment.

### 1. Distinguish ownership, layers, interfaces and runtime

Use four ownership areas: Core, Admin, Modules, Themes. Describe the entire software system through the following complementary architecture concerns:

| Concern | Owns or provides | Must not do |
|---|---|---|
| Core | Bootstrap, shared identity, authorization, registries, runtime, platform policies | Product-specific domain rules |
| Backend | Application use cases, domain behavior, transactions, data access, jobs | Duplicate rules in transport or UI |
| Frontend | Application shell, accessible UI, state, navigation, presentation | Direct DB access, sole authorization |
| API | Stable HTTP contracts, request/response validation, adapters | Expose private persistence objects by default |
| Admin | Trusted management interface and operations | Become an optional Module or duplicate management logic |
| Modules | Vertical functional slices with public contracts and owned data | Import private implementation of other Modules |
| Integrations | Translation and reliable communication with external systems | Leak vendor models into Core or bypass ownership |
| Themes | Tokens, permitted templates and assets | Business logic, authentication or permission decisions |
| Data | Ownership, persistence, consistency, migration and retention | Unrestricted shared schema access |
| Security | Trust, identity, authorization, privacy, supply chain | Assume network locality equals trust |
| Operations | Configuration, deployment, observability, recovery | Hide failures or depend on invented capabilities |

Backend and Frontend are technical layers, API is an interface boundary, and Integrations are functional capabilities. Data, Security and Operations are cross-cutting concerns. They do not create new package categories or require separate deployable services. A Module can contribute backend use cases, frontend descriptors, HTTP operations and integration adapters within one package.

Default deployment: a standalone modular monolith, one active Go Core process with server-rendered frontend, PostgreSQL, local assets and optional independently supervised external Module processes. Standalone means no mandatory cluster, external queue, SaaS control plane or remote package registry; it does not mean embedding PostgreSQL into the executable. Scale up and tune this topology first. Scale out only after an explicit requirement, design and verification gate. Introduce a separate service only after an ADR establishes an actual independent scaling, availability, trust or deployment need. A C4 container means a separately running application or data store, not necessarily a Docker container.

### 2. Architectural invariants

- Dependencies point toward stable contracts and owned domain/application behavior, not from domain behavior to HTTP, UI, SQL or vendor SDKs.
- Composition roots construct dependencies explicitly. Do not introduce global mutable service locators or runtime dependency injection frameworks without a demonstrated need.
- One use case has one authoritative implementation and authorization policy. HTTP, CLI, Admin, jobs and Module RPC are adapters into it.
- A Module is a vertical feature boundary, not a collection of unrelated controller files. Own behavior, public contracts, storage, tests and operational lifecycle together.
- Core can boot, authenticate an administrator and recover without optional Modules or external services.
- External executable Modules use versioned contracts and explicit trust. Built-in Modules are trusted code. Neither declarative permissions nor a separate process automatically sandbox arbitrary code.
- Changes to public contracts, persisted state and trust boundaries require compatibility analysis and evidence.
- No feature is complete merely because its directory, UI control, API schema or interface exists.

### 3. Backend architecture — vertical slices and dependency direction

Organize behavior by owner and use case. Within an owner, use small Go packages. A simple CRUD use case may need only a service and store; introduce richer domain modeling when invariants, lifecycle or complex rules justify it.

| Responsibility | Design rule |
|---|---|
| Transport adapters | Parse bounded input, authenticate, map errors, call application service, serialize result |
| Application service | Authorize use case and object scope, coordinate transaction and dependencies, return typed result |
| Domain behavior | Enforce actual business invariants; no HTTP, UI, vendor SDK or SQL dependency |
| Ports | Small interfaces owned by the consuming use case when substitution or boundary is needed |
| Infrastructure adapters | PostgreSQL, filesystem, HTTP clients, clock, external SDKs; translate errors and models |
| Composition | Wire concrete implementations in bootstrap or Module entry point |

Prefer explicit constructor injection, typed values, context cancellation and ordinary Go errors. Do not introduce a repository interface per table, an interface per struct, a generic CRUD framework, or a command/event bus for every call. Use a transaction boundary at the use case, not an HTTP handler or a hidden per-repository transaction. A request may call more than one owned repository under the same transaction. Cross-owner writes require an explicit service contract and consistency decision; never assume separate processes share one ACID transaction.

Keep domain objects, persistence rows, HTTP DTOs and UI view models separate when their invariants or public shape differ. Do not duplicate identical structs purely to satisfy a diagram. Return stable domain/application errors and translate them at transport boundaries; never leak SQL errors or stack traces to clients.

### 4. Architecture views

The following C4-inspired Mermaid views describe different levels of the same target design. Do not mix deployment units with logical packages. For each actual product, replace abstract actors and external systems with confirmed ones; remove unused paths.

#### V01 — System context (C4 level 1)

```mermaid
flowchart LR
    USER[Application user] -->|HTTPS| SYS[Modular Go platform]
    ADMIN[Authorized administrator] -->|HTTPS or CLI| SYS
    CLIENT[Authorized API consumer] -->|Versioned HTTPS API| SYS
    SYS <-->|Approved integration contracts| EXT[External systems]
    SYS -. Optional federation .-> IDP[External identity service]
```

#### V02 — Runtime containers (C4 level 2)

```mermaid
flowchart LR
    B[Browser] -->|HTTPS| APP[Go application: HTTP, UI, API, Core, Admin and built-ins]
    CLI[CLI] -->|Authorized management interface| APP
    APP -->|Scoped SQL| DB[(PostgreSQL)]
    APP -->|Approved local files| FS[(Package and asset storage)]
    APP <-->|Authenticated versioned RPC| PLUG[Optional external Module process]
    PLUG -->|Scoped storage if required| DB
    APP <-->|Integration adapter| EXT[External system]
    PLUG <-->|Approved network access| EXT
```

#### V03 — Logical components (C4 level 3)

```mermaid
flowchart TB
    H[HTTP middleware and routing] --> UI[Frontend and Admin adapters]
    H --> API[Public API adapters]
    CLI[CLI adapter] --> APP[Application services]
    UI --> APP
    API --> APP
    APP --> IAM[Core authorization and identity]
    APP --> MOD[Module-owned use cases]
    MOD --> DOMAIN[Owned domain rules]
    MOD --> PORT[Owned ports and public contracts]
    PORT --> STORE[Persistence adapter]
    PORT --> INTEG[Integration adapter]
    PORT --> RPC[External Module RPC adapter]
    STORE --> DB[(Owned data)]
    INTEG --> REMOTE[External systems]
    UI --> RENDER[Shared renderer]
    THEME[Validated Theme] --> RENDER
```

#### V04 — Source dependency rule

```mermaid
flowchart TD
    BOOT[Composition root] --> HTTP[HTTP and CLI adapters]
    BOOT --> SQL[SQL adapter]
    BOOT --> EXT[Integration adapter]
    BOOT --> USE[Application use cases]
    HTTP --> USE
    SQL --> PORT[Consumer-owned interfaces]
    EXT --> PORT
    USE --> PORT
    USE --> DOMAIN[Domain rules and types]
    PORT --> DOMAIN
```

The arrows in V04 are source dependencies, not runtime call direction. Infrastructure implements interfaces defined at the appropriate consuming boundary. A simple owner need not create all these packages.

#### V05 — Shared use case, different entry points

```mermaid
sequenceDiagram
    actor U as User
    participant H as UI or API adapter
    participant A as Application service
    participant P as Authorization policy
    participant D as Owner store
    U->>H: Submit operation
    H->>H: Authenticate and validate transport
    H->>A: Typed request and actor
    A->>P: Check operation and resource scope
    alt Authorized
        A->>D: Execute owner transaction
        D-->>A: Committed result
        A-->>H: Typed result
        H-->>U: HTML or API representation
    else Denied
        A-->>H: Stable denial error
        H-->>U: Safe error response
    end
```

### 5. Requirements and quality attributes before implementation

Document stakeholders, system context, actual use cases, non-goals, constraints, data classification, deployment and operational ownership. Identify the highest-risk unknowns. Separate functional requirements from quality attributes. Do not invent traffic targets, compliance claims or availability guarantees.

Use a traceable requirement record: ID, stakeholder, requirement, rationale, priority, owner, acceptance test, dependencies and status. Mark assumptions separately. A quality scenario must specify stimulus, environment, affected component, expected response and measurable response criterion.

| Quality attribute | Example acceptance scenario (target to be agreed) |
|---|---|
| Availability | An optional Module exits; login and Admin remain usable; affected operations return controlled errors |
| Performance | A representative workload at agreed concurrency meets measured latency and resource budgets |
| Recoverability | Restore a backup into an isolated environment within agreed RTO/RPO; verify data and identity |
| Modifiability | Add a compatible Module without changing private Core implementation |
| Security | Unauthorized actor cannot read or mutate another owner's resources through UI, API, job or RPC |
| Compatibility | Supported older API clients and Module packages continue to work after a compatible release |
| Usability | A user completes critical tasks with keyboard and assistive technology; errors are understandable |
| Operability | An operator can identify the failing owner, request and recovery action without exposing secrets |

Use agreed numerical targets where appropriate. Record baseline measurements and test environment. A design aspiration is not a measured result.

## Architecture Diagrams — Normative Boundaries and Illustrative Flows

These Mermaid diagrams describe the intended architecture, not deployed software. The four architectural parts and two package types are unchanged. Diagram nodes such as supervisor, registry, SDK and package manager are internal responsibilities, not additional architectural parts. Optional paths apply only when the corresponding capability is required and implemented. Keep diagrams synchronized with the implementation and ADRs.

### D01 — Platform context and ownership

```mermaid
flowchart TB
    U[Browser / API client] --> HTTP[Core HTTP server]
    O[Authorized operator / CLI] --> MGMT[Core management services]
    subgraph FOUNDATION["Trusted foundation"]
        HTTP --> IAM[Core identity and authorization]
        HTTP --> ADMIN[Admin control plane]
        ADMIN --> MGMT
        MGMT --> MM[Module manager]
        MGMT --> TM[Theme manager]
        MM --> REG[Registries and public contracts]
        MM --> SUP[External process supervisor]
        TM --> SHELL[Application shell and renderer]
        REG --> SHELL
        IAM --> DB[(PostgreSQL)]
        MGMT --> DB
    end
    REG --> BI[Built-in Modules]
    SUP <-->|Versioned local RPC| EXT[External Modules]
    TM --> TH[Runtime Theme packages]
    BI --> OWN[Module-owned data]
    EXT --> OWN
    ADMIN --> FALLBACK[Embedded trusted Admin appearance]
```

### D02 — Execution and trust boundaries

```mermaid
flowchart LR
    subgraph HOST["Trusted Go application process"]
        C[Core / Admin]
        B[Built-in Module code]
        C <-->|Public Go SDK| B
        G[RPC gateway and supervisor]
        C --> G
    end
    subgraph PROC["External Module process"]
        P[Module executable]
        S[Module services]
        P --> S
    end
    G <-->|Authenticated local RPC| P
    S --> M[(Scoped Module storage)]
    C --> D[(Core-owned storage)]
    T[Declarative Theme assets] --> R[Trusted renderer]
    C --> R
    R --> V[Browser]
```

A process boundary contains ordinary crashes; it does not prevent malicious code from accessing resources available to its OS identity. Real isolation requires enforced OS restrictions. Built-in Modules share the process and its privileges. Theme content is rendered by trusted code under the documented Theme policy.

### D03 — Dependency graph and activation order

```mermaid
flowchart TD
    C[Core public contracts] --> A[Module A]
    A --> B[Module B requires A]
    A --> D[Module D requires A]
    B --> E[Module E requires B]
    D -. Optional service if enabled .-> E
```

Arrows point from prerequisite to dependent. Resolve required dependencies first; reject required cycles. Optional edges do not silently become required dependencies. Stable tie-breaks determine ordering; disable and shutdown use reverse required dependency order.

### D04 — Module administrative lifecycle

```mermaid
stateDiagram-v2
    [*] --> Discovered
    Discovered --> Validated: metadata and trust checks
    Validated --> Installed: stage and commit package
    Installed --> Activating: authorized enable
    Disabled --> Activating: authorized enable
    Activating --> Enabled: migrations start and publish succeed
    Activating --> Failed: validation or start fails
    Enabled --> Disabling: authorized disable
    Enabled --> Failed: runtime failure after retry policy
    Disabling --> Disabled: withdraw and drain
    Disabling --> Failed: stop or reconciliation fails
    Failed --> Disabled: reconcile safely
    Installed --> Uninstalled: dependency checks
    Disabled --> Uninstalled: dependency checks
    Uninstalled --> Installed: compatible reinstall
    Uninstalled --> DataRemoved: separate confirmed purge
```

This is a conceptual operation-state view. Persist desired state, installed version, operation progress and observed health separately; never infer that an installed or enabled package is healthy. An incompatible package cannot activate. An uninstall does not purge data.

### D05 — Package installation and enablement

```mermaid
sequenceDiagram
    actor A as Administrator
    participant M as Management service
    participant P as Package validator
    participant R as Registry
    participant S as Supervisor
    A->>M: Inspect package
    M->>P: Read bounded metadata without executing
    P-->>M: Compatibility, trust and dependency plan
    M-->>A: Plan and warnings
    A->>M: Authorize installation
    M->>P: Stage and verify immutable artifacts
    M->>R: Persist installed and disabled state
    M-->>A: Installed, not active
    A->>M: Authorize enable
    M->>R: Lock operation and validate prerequisites
    M->>M: Apply approved migrations
    M->>S: Start external process and negotiate
    S-->>M: Identity, contracts and readiness
    M->>M: Validate and stage contributions
    alt All checks succeed
        M->>R: Publish active contributions
        M-->>A: Enabled
    else Any check fails
        M->>S: Stop or quarantine process
        M->>R: Record failure and withdraw contributions
        M-->>A: Recovery guidance
    end
```

For built-in Modules, the trusted in-process lifecycle replaces process startup. A failed enable may leave successfully applied migrations; do not promise database rollback.

### D06 — External process handshake

```mermaid
sequenceDiagram
    participant S as Core supervisor
    participant G as Core RPC gateway
    participant P as Module process
    S->>S: Verify executable and allocate private runtime
    S->>P: Spawn without shell using scoped bootstrap
    S->>G: Register expected process identity
    P->>G: Establish authenticated local channel
    G->>P: Negotiate supported protocol and challenge
    P-->>G: Identity, version and supported capabilities
    G->>G: Verify package identity and peer credentials
    G->>P: Initialize granted capabilities and config
    P-->>G: Registration descriptors
    G->>G: Validate namespaces and permissions
    G->>P: Start and check readiness
    P-->>G: Ready
    G-->>S: Eligible for activation
```

The exact transport direction may differ in the implementation. A nonce alone is not authentication. Bind the channel to the expected executable/process identity and enforce peer authentication and permissions.

### D07 — Permission-aware request into an external Module

```mermaid
sequenceDiagram
    actor U as User
    participant H as Core HTTP gateway
    participant A as Core authorization
    participant M as External Module
    participant D as Module-owned data
    U->>H: Request registered Module route
    H->>A: Verify session, permission and scope
    alt Denied or Module inactive
        H-->>U: Appropriate denial or unavailable response
    else Authorized
        H->>M: Typed operation and scoped actor context
        M->>M: Validate operation and resource scope
        M->>D: Parameterized scoped query
        D-->>M: Authorized result
        M-->>H: Typed response or bounded error
        H->>H: Validate and render trusted response
        H-->>U: HTML or documented API response
    end
```

### D08 — Data ownership and service boundaries

```mermaid
flowchart LR
    A[Module A] --> AD[(A-owned schema)]
    B[Module B] --> BD[(B-owned schema)]
    C[Core] --> CD[(Core-owned schema)]
    B -->|Declared dependency and public contract| AS[A public service]
    AS --> A
    B -->|Scoped identity / authorization request| C
    A -->|Scoped identity / authorization request| C
```

Do not grant Module B direct write access to Module A's private schema. A shared physical PostgreSQL instance is not equivalent to shared unrestricted credentials.

### D09 — Hooks, events and transaction boundary

```mermaid
flowchart TD
    REQ[Authorized operation] --> HOOK[Optional typed synchronous hook]
    HOOK -->|Reject| ERR[Return controlled error]
    HOOK -->|Accept| TX[Owner transaction]
    TX -->|Rollback| ERR
    TX -->|Commit| EVENT[Publish completed event]
    EVENT --> SUB[Authorized subscribers]
    SUB --> LOG[Handle or record subscriber failure]
```

If durable delivery is required, persist the event in an outbox in the same transaction and deliver asynchronously. Otherwise document the in-memory loss window. Subscribers cannot retroactively veto committed operations.

### D10 — Theme resolution and fallback

```mermaid
flowchart TD
    REQ[Application render] --> ADMIN{Protected Admin?}
    ADMIN -->|Yes| BUILTIN[Embedded trusted appearance]
    ADMIN -->|No| ACTIVE{Active Theme valid?}
    ACTIVE -->|No| BUILTIN
    ACTIVE -->|Yes| CHILD[Resolve active Theme tokens and assets]
    CHILD --> PARENT[Resolve missing allowed values from parent]
    PARENT --> DEFAULT[Resolve remaining values from embedded defaults]
    DEFAULT --> OVERRIDE[Apply validated administrator overrides]
    OVERRIDE --> RENDER[Render trusted shell]
    BUILTIN --> RENDER
```

Only explicitly permitted overrides participate. A Theme failure must not block authentication or recovery.

### D11 — Module update and recovery

```mermaid
flowchart TD
    START[Requested update] --> PLAN[Verify compatibility and migration plan]
    PLAN --> BACKUP[Verify required backup]
    BACKUP --> STAGE[Stage immutable new package]
    STAGE --> DRAIN[Withdraw routes and drain old runtime]
    DRAIN --> MIG[Apply approved migrations]
    MIG --> NEW[Start new runtime and validate]
    NEW --> OK{Ready and compatible?}
    OK -->|Yes| COMMIT[Commit active version and publish]
    OK -->|No| SAFE{Old code compatible with current schema?}
    SAFE -->|Yes| OLD[Restore old runtime and validate]
    SAFE -->|No| REC[Keep Module inactive and enter controlled recovery]
    OLD --> DONE[Report update failure and outcome]
    REC --> DONE
```

Failures at any stage must be persisted and reconciled; do not blindly repeat migrations. Restore of persistent data is a separate authorized operation.

### D12 — Independent Module development and release

```mermaid
flowchart LR
    SPEC[Real requirement] --> CONTRACT[Select public SDK and protocol]
    CONTRACT --> CODE[Implement Module in own repository]
    CODE --> TEST[Unit, contract and integration tests]
    TEST --> BUILD[Build target executable]
    BUILD --> PKG[Manifest, assets, migrations and checksums]
    PKG --> TRUST[Sign or approve trusted artifact]
    TRUST --> RELEASE[Versioned Module release]
    RELEASE --> STAGE[Install into staging Core]
    STAGE --> ACCEPT[Verify enable, update and disable]
    ACCEPT --> PROD[Authorized production deployment]
```

### D13 — Startup and recovery

```mermaid
flowchart TD
    BOOT[Start Core] --> CFG[Validate deployment config]
    CFG --> DB[Check database and Core schema]
    DB --> IAM[Initialize identity and Admin]
    IAM --> MODE{Recovery mode?}
    MODE -->|Yes| SAFE[Embedded Admin, no optional Module activation]
    MODE -->|No| GRAPH[Resolve enabled Module graph]
    GRAPH --> ACT[Activate in dependency order]
    ACT --> HEALTH[Report per-Module state]
    HEALTH --> READY[Core readiness based on mandatory services]
    SAFE --> READY
```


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

A single active Go Core service and a PostgreSQL database are the default operational model. A standalone installation may use a local database or an explicitly configured remote PostgreSQL instance; the normal reference deployment keeps both on one host. Do not equate containers with clustering or production with high availability.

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
    Health(context.Context) (HealthStatus, error)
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


## External Module / Plugin Development Handbook

In this blueprint, the word plugin means an independently installable external Module. It is not a third package type. This section specifies how an engineer designs, implements, tests, packages and operates one. It is a recipe for a future platform and its SDK, not a claim that the commands, Go imports, RPC services or package format already exist. Use test-only fixtures to prove the contracts; do not invent production business features.

### 1. Select the execution model before writing code

| Criterion | Built-in Module | External Module (plugin) |
|---|---|---|
| Distribution | Main application binary | Separate immutable package |
| New Go code | Rebuild and deploy Core binary | Install compatible prebuilt executable |
| Communication | Public typed Go interfaces | Versioned local RPC |
| Failure boundary | Shared process | Separate process; supervised |
| Trust | Fully trusted in-process code | Approved executable; actual privileges depend on OS policy |
| Lifecycle | Register, activate, stop behavior | Install, activate, supervise, update, uninstall |
| UI | Trusted templates and view models | Declarative descriptors by default |
| Data | Owned tables and explicit services | Scoped storage or authorized data service |

Choose built-in when deployment as part of the application is acceptable. Choose external when independent releases and installation are required. Do not use Go native plugin.Open as the default: native plugins are subject to platform, toolchain and dependency compatibility constraints and share process privileges. Do not introduce a second extension taxonomy.

### 2. Establish the Module contract

Before implementation, record a Module design note with:

- Stable reverse-domain ID, owner, publisher, license, purpose and explicit non-goals.
- Runtime mode, supported Core/SDK/protocol ranges and target OS/architecture.
- Required and optional Module dependencies, including the exact public contracts consumed.
- Owned data, migration plan, retention, backup/restore and uninstall behavior.
- Public operations, routes, navigation, Admin settings, permissions and resource-level checks.
- Events published/subscribed, hooks consumed/provided, UI regions and scheduled jobs only when needed.
- Required filesystem/network/secret access, requested capabilities, trust class and operational resource budget.
- Failure, cancellation, retry, health, upgrade and rollback behavior.
- Contract tests and acceptance criteria.

Never begin by adding arbitrary access to Core internals. If a necessary extension point is missing, propose a small versioned public contract, review its security implications, and test it before implementing the Module.

### 3. Module repository and dependency direction

Recommended standalone external Module repository (adapt to real requirements):

```text
module/
  cmd/module/main.go          # process entry point and composition
  internal/
    module/                   # lifecycle and registration
    service/                  # actual Module operations
    store/                    # owned data access, if needed
    transport/                # RPC adapter, not business logic
    ui/                       # typed view models, if needed
  migrations/                 # owner-scoped immutable migrations
  assets/                     # approved local assets
  schemas/
    config.schema.json
  tests/
    contract/
    integration/
  manifest.json               # one selected canonical manifest format
  go.mod
  go.sum
  README.md
  CHANGELOG.md
  LICENSE
  SECURITY.md
  .github/workflows/          # if GitHub CI is used
```

Use a real module path owned by the publisher. Import only the published platform SDK and generated public protocol packages; never import the Core application's internal packages. Pin compatible SDK and toolchain versions. Do not copy SDK source or generated RPC definitions into each Module. If the platform uses a monorepo, publish the public Go SDK as a separately consumable Go module when independent releases require it; keep protocol definitions canonical and versioned.

```mermaid
flowchart TD
    ENTRY[cmd/module] --> LIFE[Lifecycle adapter]
    LIFE --> SVC[Module service]
    LIFE --> RPC[Public SDK and generated RPC stubs]
    SVC --> STORE[Module-owned repository]
    SVC --> CONTRACT[Public service interfaces]
    RPC --> PROTO[Versioned protocol definitions]
    CONTRACT --> SDK[Public SDK contracts]
```

### 4. Manifest and registration descriptors

The manifest is inspected before the executable starts. The following JSON illustrates the existing conceptual Module manifest fields using the recommended single JSON format. It is a technical fixture, not a business Module. Use the actual versioned schema when implemented; if the platform selects YAML, use YAML consistently instead.

```json
{
  "manifest_version": 1,
  "id": "org.example.contract-fixture",
  "name": "Contract Fixture",
  "version": "1.0.0",
  "type": "module",
  "publisher": {"name": "Example", "license": "MIT"},
  "compatibility": {
    "core": ">=1.0.0 <2.0.0",
    "module_api": ">=1.0.0 <2.0.0",
    "rpc_protocol": [1]
  },
  "runtime": {
    "mode": "external",
    "executable": "bin/module",
    "operating_systems": ["linux"],
    "architectures": ["amd64"]
  },
  "dependencies": {"required": {}, "optional": {}, "conflicts": {}},
  "permissions": ["module.org.example.contract-fixture.status.view"],
  "capabilities": [],
  "configuration": {"schema": "schemas/config.schema.json"},
  "contributes": {
    "routes": [],
    "navigation": [],
    "admin": [],
    "events": [],
    "hooks": [],
    "ui_regions": []
  },
  "data": {"migrations": []},
  "security": {"requested_capabilities": []}
}
```

Do not interpret the permission string as a grant. Core owns role assignment. Do not interpret requested capabilities as actual OS sandboxing. Validate package identity, version, runtime and manifest against the registry before accepting registration. Runtime descriptors may narrow declared capabilities but cannot expand approved permissions or access. Define a canonical representation for IDs, route patterns, versions and hashes. Validate duplicate identifiers and reserved namespaces. The manifest's compatibility fields are evaluated independently.

### 5. Design the public Go SDK

Keep the SDK usable without importing the platform server. Separate contract types from transport adapters. The following proposed Go types illustrate a capability-oriented design; adapt them to the canonical schemas and compile/test them when implemented.

```go
package module

import "context"

type Module interface {
    Manifest() Manifest
    Register(context.Context, Registrar) error
}

type Initializer interface {
    Initialize(context.Context, InitContext) error
}

type Starter interface {
    Start(context.Context) error
}

type Stopper interface {
    Stop(context.Context) error
}

type HealthChecker interface {
    Health(context.Context) (HealthStatus, error)
}

type Registrar interface {
    RegisterPermission(PermissionDescriptor) error
    RegisterRoute(RouteDescriptor, Handler) error
    RegisterNavigation(NavigationDescriptor) error
}

type Handler func(context.Context, OperationRequest) (OperationResult, error)
```

The types referenced above must be defined in the actual SDK; this is an interface sketch, not a complete compilable package. Add optional registrars for jobs, events, hooks, UI regions and migrations only when needed. A Module with no UI must not implement dummy routes. Keep service interfaces small, typed and versioned.

Registration MUST stage descriptors rather than immediately mutate live global state. Validate the complete contribution set before publication. Initialization may allocate resources and validate configuration, but must not publish routes or launch uncontrolled goroutines. Start launches bounded work; Stop cancels and drains it. All lifecycle calls are bounded by context deadlines. Make repeated calls safe or return a documented invalid-state error.

The external SDK adapts serializable descriptors and operation IDs to the RPC protocol; it cannot send Go function pointers across a process boundary. The built-in SDK can use Go handlers directly while sharing the same permission, route and lifecycle semantics.

### 6. Define the external RPC protocol

Use Protocol Buffers and gRPC as the default proposal. A platform-owned protocol is the compatibility contract. HashiCorp go-plugin may be used for process/transport plumbing if justified, but its API is not the application SDK. Do not expose unrestricted net/rpc reflection or arbitrary method dispatch.

Illustrative minimal protocol slice:

```proto
syntax = "proto3";

package platform.module.v1;

service ModuleRuntime {
  rpc Negotiate(NegotiateRequest) returns (NegotiateResponse);
  rpc Initialize(InitializeRequest) returns (Registration);
  rpc Start(StartRequest) returns (StartResponse);
  rpc Health(HealthRequest) returns (HealthResponse);
  rpc Invoke(InvokeRequest) returns (InvokeResponse);
  rpc Stop(StopRequest) returns (StopResponse);
}

message NegotiateRequest {
  string expected_module_id = 1;
  string expected_package_version = 2;
  repeated uint32 supported_protocol_majors = 3;
  bytes challenge = 4;
}

message NegotiateResponse {
  string module_id = 1;
  string package_version = 2;
  uint32 selected_protocol_major = 3;
  bytes challenge_response = 4;
  repeated string requested_capabilities = 5;
}

message InitializeRequest {
  repeated string granted_capabilities = 1;
  bytes validated_config_json = 2;
  string config_schema_version = 3;
}

message RouteDescriptor {
  string id = 1;
  string method = 2;
  string relative_path = 3;
  string permission = 4;
  string operation_id = 5;
  string request_schema_id = 6;
  string response_schema_id = 7;
}

message Registration {
  repeated RouteDescriptor routes = 1;
  repeated string permissions = 2;
}

message StartRequest {}
message StartResponse {}
message HealthRequest {}

message HealthResponse {
  enum Status {
    STATUS_UNSPECIFIED = 0;
    READY = 1;
    DEGRADED = 2;
    NOT_READY = 3;
  }
  Status status = 1;
  string safe_summary = 2;
}

message InvokeRequest {
  string operation_id = 1;
  string request_id = 2;
  bytes scoped_actor_assertion = 3;
  bytes validated_payload_json = 4;
  string idempotency_key = 5;
}

message InvokeResponse {
  bytes payload_json = 1;
}

message StopRequest {}
message StopResponse {}
```

This is a proposed starting slice, not a final protocol. Prefer typed protobuf messages for stable operations; if JSON payloads are necessary for extensibility, use registered versioned schemas, strict validation, size limits and known operation IDs. Do not accept arbitrary method names, SQL, shell commands or serialized Go objects. Use gRPC status codes consistently and return sanitized errors. The transport must authenticate both peers; a challenge echo is not proof of identity. Define the actual challenge proof or remove that field if authenticated transport already provides the necessary binding. Never invent cryptographic protocols.

If the Module needs to call Core, define a separate narrow Core-facing service (e.g. authorized resource lookup or event publication) over an authenticated channel. Do not expose the entire Admin API or a generic database/query endpoint. Verify the Module's identity and grant on every call. Keep Core-to-Module and Module-to-Core trust directions explicit; do not create an unauthenticated callback port.

Use generated stubs, reserve removed protobuf field numbers and names, never reuse them, and add compatibility tests for old/new peers. For a breaking protocol change, introduce a new major package and explicit negotiation. Reject unsupported peers before initialization. Document limits for message size, concurrent requests, deadlines, cancellation, streaming and backpressure. Do not retry mutations unless their idempotency contract allows it.

### 7. Implement the process entry point and supervisor

The external executable should do only composition and transport startup in main. It loads the minimum trusted bootstrap configuration, initializes its own services, binds the approved private transport and serves the protocol. Business logic lives in Module services, not in the RPC adapter.

Core supervisor responsibilities:

1. Resolve the immutable installed artifact from the registry; verify its checksum and approved publisher policy.
2. Allocate a private runtime directory and endpoint with restrictive permissions. Prefer Unix domain sockets on Linux.
3. Start an explicit executable path with exec.CommandContext or a deliberate long-lived process supervisor; never interpolate untrusted strings into a shell command. Use a lifecycle context, not an individual HTTP request context.
4. Pass only an allow-listed environment and required file descriptors or protected bootstrap references. Never inherit Core database passwords, signing keys or unrelated secrets. Avoid secrets in argv, logs and process listings.
5. Authenticate the expected peer (for example protected socket plus OS peer credentials and an ephemeral bootstrap credential, or mutually authenticated TLS when appropriate). Bind it to the registry identity and selected process instance. Do not rely on a self-reported Module ID.
6. Negotiate protocol, initialize, validate contributions, start, check readiness and publish only after success.
7. Monitor process exit and health independently; capture bounded stdout/stderr with trusted source metadata.
8. Withdraw active routes and pause jobs when unavailable; apply bounded exponential backoff with jitter and a restart budget. Distinguish configuration incompatibility from transient crashes. Never restart forever.
9. On disable/update/shutdown, stop new calls, drain in-flight work, request graceful stop, enforce a deadline, terminate the owned process group if needed, reap it and clean its private runtime files.
10. Reconcile stale runtime records after Core restart; do not kill unrelated processes using a stale PID. Use process identity checks or OS supervisor ownership.

Default trusted external execution does not imply a sandbox. If third-party executable code is not fully trusted, require a separately designed and tested OS isolation policy before permitting installation. No shared unrestricted database credentials, host mounts or privileged sockets.

### 8. Implement routes, permissions and actor propagation

A Module registers relative route descriptors; Core owns the public route and middleware. Example conceptual contribution:

```json
{
  "id": "status",
  "method": "GET",
  "relative_path": "/status",
  "permission": "module.org.example.contract-fixture.status.view",
  "operation_id": "status.read",
  "request_schema_id": "status.request.v1",
  "response_schema_id": "status.response.v1"
}
```

Core resolves this under /m/org.example.contract-fixture/status (or the explicitly registered API namespace). It rejects reserved paths, collisions, unknown permission IDs, unknown schemas and undeclared operation IDs. The Module cannot register /admin, /login or another Module's namespace. Module Admin routes use /admin/m/<module-id>/ and always require appropriate Admin authorization.

For each request:

- Core checks active state, current authenticated identity, permission, tenant/object scope where applicable, CSRF for browser mutations and rate limits.
- Core maps the request to a known typed operation. Validate inputs and enforce request limits before dispatch.
- Propagate a narrow authenticated actor context bound to the Module audience, operation, authorized scope, request ID and short validity. Never forward the browser's session cookie or unrestricted Core credentials.
- The Module validates the context and checks the actual resource ownership/scope before reading or mutating data. If scope cannot be proven, deny. Core's route-level check does not replace object-level authorization.
- Module returns a bounded typed result or sanitized error. Core validates output and renders trusted HTML or documented API responses.
- Audit high-risk mutations with actor, Module identity, operation, target, outcome and correlation ID. Never log assertions or credentials.

The actor assertion format must be deliberately designed using established authenticated mechanisms; a plain user ID is insufficient. Module-to-Core calls must authenticate the Module and independently authorize the requested operation. A trusted Module is still subject to the public contract.

### 9. Implement Module UI without breaking the Theme system

The Module describes what it contributes; the platform controls rendering and the active Theme. Start with declarative navigation, pages, tables, forms, actions and named regions. A page descriptor may reference registered operation IDs, response schema, permission, translation key and approved component type. Do not allow arbitrary HTML, script URLs, inline JS or unrestricted CSS in declarative descriptors.

```mermaid
flowchart LR
    M[Module operation] --> VM[Validated view model]
    VM --> R[Core shared component renderer]
    T[Active Theme tokens] --> R
    R --> UI[Application page]
    IAM[Core authorization] --> VM
```

Example conceptual page flow: a navigation item references a registered route; that route invokes a read operation; the response provides typed table rows; Core renders the standard table, permission-filtered actions and Theme tokens. Forms submit through registered operations with CSRF and server-side validation. Never make a client-side action the only permission check.

If a Module needs rich custom frontend behavior, document why declarative rendering is insufficient. Choose trusted server-rendered templates for approved code or a deliberately isolated origin/frame with narrow messages for less-trusted rich UI. A Module must not inject code into Admin or globally alter the active Theme. UI extensions remain Module contributions, not a separate package type.

### 10. Configuration, secrets and outbound access

Each Module owns a versioned settings schema. Separate non-secret settings from secret references. Validate defaults, required fields, type/range constraints and restart requirements. Apply changes through the shared management service and audit them without logging secret values.

Pass only settings required by the Module. If a secret is required, use a scoped secret reference resolved through an authorized service or protected runtime injection. Never expose a list of all platform secrets. Support test-connection only when a real connection exists; use bounded timeouts, safe error messages and SSRF controls. Document allowed destinations and network policy. A manifest's network declaration is not enforcement.

Configuration updates must define whether they are live-reloadable or require restart. Validate new config before switching; retain previous valid config where policy permits. Do not silently start with insecure defaults after validation fails.

### 11. Module storage and migrations

Choose the smallest storage model that satisfies the real Module requirement:

| Model | When to use | Boundary |
|---|---|---|
| No persistent data | Stateless operation | No database credential |
| Core-mediated public data service | Module needs a defined shared capability | Narrow authorized operations |
| Owned PostgreSQL schema | Structured persistent Module data | Restricted Module-specific runtime role |
| Owned files | Module-specific files or artifacts | Scoped directory and access policy |

For external Modules with SQL storage, provision a dedicated runtime role and schema or equivalent enforceable access. Use a separate controlled migration identity where needed. Revoke unnecessary PUBLIC privileges, constrain search_path, schema-qualify sensitive objects and avoid owner/superuser privileges for runtime code. Review privileges and cross-schema references. Do not execute arbitrary third-party SQL with the Core owner role. If restricted migrations cannot be safely supported, require reviewed trusted migrations or a controlled migration service.

Migration identity is Module ID + migration version + checksum. Record applied history and serialize migration operations. Test clean installation, upgrades from each supported prior release, failure midway, checksum mismatch and incompatible rollback. Keep migrations immutable after release. Preserve data on disable and package uninstall; purge is separately authorized and confirmed.

### 12. Module-to-Module integration, hooks and events

Declare required and optional dependencies in the manifest. Consume only versioned public service contracts. A service descriptor should identify owner, service ID, major version, supported operations and authorization policy. Do not call another Module's private RPC endpoint directly to bypass Core authorization. For external calls, use the mediated gateway when required; authenticate caller and callee and bound call depth/time to prevent recursive dependency loops.

Use synchronous hooks only for explicitly owned extension points requiring validation, transformation or veto. Define priority, tie-break, typed inputs/outputs, timeout, failure policy and allowed mutation. Do not allow arbitrary hooks to modify identity or permission decisions. In-process hooks require cooperative cancellation; external calls can be terminated at the transport/process boundary.

Publish completed events after commit. Include event ID, type, schema version, owner, timestamp, correlation ID and minimized payload. Subscribers must be authorized and idempotent where delivery may repeat. If reliable delivery is required, use an outbox and persisted delivery state; otherwise document best-effort semantics. Do not leak protected data through events. Stop subscriptions and jobs when the Module is disabled.

### 13. Background jobs and health

A Module registers jobs through the SDK only if needed. Core owns scheduling policy or explicitly delegates it. Define job ID, owner, execution identity, timeout, concurrency limit, cancellation, retry and idempotency. Avoid hidden goroutines and independent unmanaged schedulers. Do not run disabled Module jobs. Persist job state only when required; document delivery guarantees.

Expose readiness separately from liveness. Health must report actual dependency state, not a hardcoded success response. Keep checks cheap, bounded and sanitized. Use structured logs with Module ID, version, instance ID, operation and correlation ID; report metrics for latency, error rate, restarts and job outcomes where implemented. Do not make optional Module failures automatically mark Core unready.

### 14. Build and package an external Module

Use reproducible builds and pin the Go toolchain and dependencies. Example developer commands (ordinary Go commands; adapt target and paths to the actual project):

```sh
go mod tidy
go mod verify
go fmt ./...
go vet ./...
go test ./...
go test -race ./...
mkdir -p dist/linux-amd64/bin
GOOS=linux GOARCH=amd64 go build -trimpath \
  -o dist/linux-amd64/bin/module ./cmd/module
```

Run race tests on a supported host/toolchain; do not assume cross-compiled binaries can be executed there. Choose CGO settings deliberately according to dependencies. Test the actual target executable in a matching staging environment. Include build version and source revision via a documented build process. Do not silently substitute another dependency if a build fails.

Proposed package structure (one archive per target when appropriate):

```text
org.example.contract-fixture-1.0.0-linux-amd64/
  manifest.json
  bin/module
  schemas/config.schema.json
  migrations/
  assets/
  checksums.json
  LICENSE
  README.md
  CHANGELOG.md
  sbom.json
  signature/                 # only when signing policy implemented
```

Do not include empty directories merely for appearance. Define a single archive format and canonical checksum/signature policy. The signed metadata must bind the manifest, identity, version, target and every executable or other security-relevant artifact. Avoid circular self-hashing: exclude the checksum document/signature from their own content list and authenticate the canonical checksum document separately. Verify all declared entries and reject unexpected executable content. Use established signing tooling and trusted keys; a checksum shipped inside an untrusted archive alone is not publisher verification.

Package extraction must reject absolute paths, traversal, duplicate entries, unsafe links, device files, oversized content and unexpected permissions. Stage in a restricted directory, verify before activation and keep immutable versioned artifacts. Do not run arbitrary install scripts or package code during inspection. Do not require a compiler on production.

### 15. Install, configure, enable and operate

Use Admin or the shared CLI management services. Proposed commands, to be implemented only if corresponding features exist:

```sh
app module inspect ./module-package.tar.gz
app module install ./module-package.tar.gz
app module list
app module inspect org.example.contract-fixture
app module enable org.example.contract-fixture
app module disable org.example.contract-fixture
app module uninstall org.example.contract-fixture
```

The exact command syntax is a proposal, not an existing executable. Inspection returns metadata, trust, compatibility, dependencies and migration impact without executing code. Install stages a disabled package. Configure validates required settings and capability approvals. Enable runs the lifecycle transaction/compensating workflow. On failure, keep Core/Admin usable and expose a specific error and safe remediation.

The operator must be able to inspect desired state, actual runtime state, installed/active version, health, granted capabilities, dependencies, registered routes and permissions, migration status, logs and restart requirements. Do not expose secret values. For built-in Modules, accurately report that new code requires a new application build.

### 16. Upgrade, compatibility and uninstall

Maintain separate version numbers for Module package, Core compatibility, SDK, RPC protocol, manifest, config, migrations and public service/event schemas. Test against the minimum and maximum supported Core versions (or representative versions within a documented support matrix). A Module release must not depend on unreleased private Core changes.

An upgrade plan includes dependency constraints, target architecture, artifact trust, config migration, schema migration, downtime, backup and rollback limits. Stage the new version before stopping the old one. Drain requests and jobs; migrate under the owner lock; start and verify new runtime; publish only when ready. Persist each step. If migration succeeded but startup failed, check old-code/schema compatibility before restoring old executable. If unsafe, keep Module inactive and require controlled recovery. Never automatically restore an entire shared database just to roll back one Module.

Disable withdraws routes, navigation, active hooks/events/jobs and stops external processes while retaining data and config. Uninstall removes applicable package artifacts after checking required dependents. Data deletion is separate and must show owned resources, backup status, dependent impact and retention constraints, require explicit confirmation and audit the result. Built-in code cannot be physically unloaded or deleted from the running binary.

### 17. Test and certify the Module contract

Maintain a test matrix with actual results and skipped tests. Minimum relevant checks:

| Area | Acceptance tests |
|---|---|
| SDK/protocol | Supported versions, incompatible peer rejection, unknown fields, malformed payloads, bounded errors |
| Manifest | Duplicate/reserved IDs, unsupported target, invalid schema, undeclared capability, missing dependencies |
| Lifecycle | Install disabled, enable, duplicate enable, failed start, crash/restart budget, disable, uninstall, interrupted operations |
| Routing/UI | Collision, reserved path, disabled route, unauthorized navigation/data, invalid response, safe rendering |
| Authorization | Deny by default, object scope, expired/wrong-audience actor assertion, revoked user, Module peer impersonation |
| Data | Clean install, ordered migrations, failed migration, checksum conflict, scoped DB access, data retained on disable |
| Operations | Deadline, cancellation, graceful stop, bounded logs, unhealthy optional Module, recovery without Module |
| Packaging | Modified executable, wrong OS/arch, traversal, unsafe links, signature/trust policy, offline install |
| Upgrade | Supported prior release, incompatible Core, interrupted update, schema/code rollback limitations |
| Theme | Shared component rendering, active Theme change, embedded Admin fallback |

Use unit tests for Module services, contract tests against the published SDK/protocol, real PostgreSQL integration tests when needed, and an isolated staging Core for lifecycle tests. Include a technical fixture executable that can deliberately return incompatible versions, malformed descriptors, time out or exit; keep it in tests, not the production Module catalog. Do not mark the platform's external Module system complete until an independently built fixture package can install, enable, serve an authorized operation, update, disable and uninstall without rebuilding Core, while Core/Admin remains available on failure.

### 18. Module developer deliverables and definition of done

Every independently released Module should deliver the actual requirement/design note, versioned manifest, source and pinned dependencies, public contract documentation, permission and capability inventory, configuration schema, owned migrations, release artifacts, checksums/trust metadata, compatibility matrix, test evidence, operator installation/update/recovery guide, changelog and license as applicable.

The platform itself must provide the canonical SDK/protocol schemas, registration validation, a developer guide, package validation and a minimal test harness before advertising third-party Module support. Scaffolding is optional but must use the same public SDK and validators as installation. No fake production Module is needed.

A Module is done only when the specified behavior works, no private Core dependency is introduced, data ownership and authorization are verified, lifecycle operations are recoverable, the release artifact is reproducible to the documented extent, and limitations are disclosed. Independent installability is a tested property, not a label.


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

## API — Contract Design and Implementation

Use one consistent public HTTP API style when an API is required. HTTP APIs, internal Go SDK, external Module RPC and integration adapters are distinct boundaries. Do not add GraphQL, public gRPC or an API gateway simply to duplicate a working REST interface. Server-rendered frontend may call application services directly in-process; it must not make loopback HTTP calls just to reuse logic.

### API ownership and specification

- Core owns shared HTTP conventions, authentication middleware, error mapping, registration and API version policy.
- Each Module owns its resource semantics, operations, DTOs, permissions and documented schemas. Core validates namespace and compatibility before activation.
- Publish an OpenAPI description for supported HTTP endpoints. Select and pin an OpenAPI version supported by the actual tooling. Use one authoritative contract source and verify generated or derived documentation against the implementation.
- Compose enabled Module specifications into a validated API catalog when useful. Clearly distinguish installed metadata from currently available endpoints. Never advertise unimplemented operations.
- Assign stable operation IDs, tags, request/response schemas, security requirements and examples using synthetic data. Generated clients are optional; do not generate business logic.

### HTTP conventions

| Concern | Default |
|---|---|
| Base paths | /api/v1/core/* and /api/v1/modules/<module-id>/* |
| Representation | application/json for ordinary API data |
| Error representation | application/problem+json following RFC 9457 |
| Read | GET/HEAD without requested state-changing side effects |
| Create | POST; 201 and Location when a resource is created |
| Replace/update | PUT for replacement; PATCH only with defined patch semantics |
| Delete | DELETE with documented authorization and idempotent semantics |
| Asynchronous work | 202 and authorized operation-status resource when required |
| Pagination | Bounded page size, stable order, cursor for changing/large datasets; offset when sufficient |
| Filtering/sorting | Explicit allow-listed fields and operators |
| Concurrency | Version field or ETag/If-Match for conflicting updates where needed |
| Authentication | Core session for same-origin UI; scoped tokens for API clients; OIDC/OAuth when justified |
| Compatibility | Additive changes within a major version where safe; explicit breaking-change policy |

Use meaningful HTTP status codes. Distinguish 400 malformed input, 401 missing/invalid authentication, 403 forbidden, 404 missing or deliberately concealed resource, 409 conflict, 412 failed precondition, 422 semantically invalid input where selected, 429 throttling and 503 temporary unavailability. Document the chosen validation conventions. Do not always return 200 with an error flag.

Use RFC 9457 problem details with stable problem type, title, status and safe detail. Add machine-readable validation errors and correlation ID only as documented extensions. Do not expose raw exceptions, credentials, internal hostnames or SQL. Enforce body size, media type, schema, field allow-list, timeouts and output validation at appropriate boundaries. Prevent mass assignment and object-level authorization failures.

### Mutations, retries and compatibility

Design idempotent semantics deliberately. For operations that need idempotency keys, scope keys to actor/client and operation, bind them to request content, persist outcomes atomically with the operation where possible, reject conflicting reuse, and document retention and in-progress behavior. A network timeout does not prove a mutation failed. Do not retry unsafe operations automatically.

For list APIs, define stable sort tie-breaks and cursor semantics; never promise a consistent snapshot unless implemented. Set resource budgets for large exports and bulk actions. Stream or run bounded asynchronous jobs when necessary. Use server-side scope filters before pagination and counts.

Use a documented version and deprecation policy, compatibility matrix and contract diff in CI. Do not remove fields, change types, narrow accepted inputs, alter authorization or reinterpret existing semantics silently. Additive enum values can still break strict clients; test supported consumers. Document retirement dates only when agreed. Maintain OpenAPI lint, schema tests, positive and negative authorization tests, and contract tests against actual handlers.

### API implementation workflow

1. Define the real use case and resource ownership.
2. Define input/output and authorization in the application service.
3. Specify HTTP contract and error semantics.
4. Implement thin adapter and validation; reuse service from UI/CLI as needed.
5. Register route, permission and schema atomically with Module activation.
6. Test malformed inputs, object scope, pagination, concurrency, retries and errors.
7. Publish the verified contract and changelog.

## Integrations — External Systems and Connector Engineering

An Integration is a functional responsibility, not a new package type. An independently installed connector is a Module; a private adapter used by one Module stays inside that Module. Core may provide narrowly scoped shared infrastructure such as HTTP transport configuration, secret references and job scheduling, but must not accumulate vendor-specific behavior.

### Integration design record

For each real external system, document the owner, supported protocol/API versions, data direction, source of truth per field, identity mapping, authentication, required scopes, network destinations, rate limits, payload limits, data classification, retention, sync frequency, consistency requirements, failure behavior, test environment and compatibility policy. No real external system should be invented for this blueprint.

Choose the smallest justified mechanism:

| Pattern | Appropriate use |
|---|---|
| Synchronous request | Immediate external result required; bounded latency |
| Scheduled polling | External source lacks reliable push or reconciliation is needed |
| Webhook | External system can notify of changes |
| Background job | Slow or retryable operation outside request latency budget |
| Import/export | Explicit user-initiated exchange or offline transfer |
| Event/outbox | Durable cross-boundary delivery needed after local commit |

### Adapter boundary and ownership

```mermaid
flowchart LR
    U[Module use case] --> P[Owned integration port]
    P --> A[Vendor adapter and mapping]
    A --> H[Bounded authenticated client]
    H <-->|External protocol| E[External system]
    A --> MAP[(Owned mapping and sync state)]
    S[Scoped secret reference] --> H
```

Use an anti-corruption layer to translate vendor models, IDs, timestamps, pagination and errors into owned types. Never let a vendor SDK become the platform's public domain model. Persist remote IDs separately from local IDs, with a unique scoped mapping where appropriate. Define conflict resolution, deletion/tombstone semantics, ownership and handling of partial or stale data. Do not silently overwrite locally owned fields.

### Outbound communication

Use context deadlines, connection and request timeouts, bounded response bodies, TLS verification, explicit proxy policy and scoped credentials. Apply SSRF protection to configurable URLs, redirects and resolved addresses; allow private endpoints only by deliberate deployment policy. Never disable certificate validation to make an integration work. Support a configured CA where appropriate.

Classify errors into permanent, transient, rate limited, authorization failure and ambiguous outcome. Retry only when safe, with capped exponential backoff and jitter; respect Retry-After within the total time budget. Do not retry invalid credentials or invalid data indefinitely. Bound concurrency and queues per integration; use circuit breaking or bulkheads when repeated remote failures justify them. Prevent retry amplification across nested layers.

Do not store raw vendor payloads by default; keep only what the product requires, redact logs and apply retention. Credential changes, test connection, sync initiation and destructive remote operations require appropriate permissions and audit. Display real last-success, last-attempt, lag, error category and disabled state.

### Inbound webhooks

```mermaid
sequenceDiagram
    participant E as External system
    participant H as Registered webhook endpoint
    participant V as Signature and replay verifier
    participant I as Durable inbox or owner transaction
    participant W as Bounded worker
    E->>H: Event with provider signature
    H->>V: Validate raw body, timestamp and source
    alt Invalid or unauthorized
        H-->>E: Reject safely
    else Verified
        H->>I: Deduplicate and durably accept if required
        I-->>H: Accepted or duplicate
        H-->>E: Documented acknowledgement
        I->>W: Process authorized event
        W->>W: Validate mapping and apply idempotently
    end
```

Register a narrow endpoint under the owning Module's approved namespace. Authenticate according to the provider protocol (for example HMAC over exact raw bytes with timestamp), compare signatures safely, limit size and reject replay where supported. Do not trust caller-supplied tenant or user identifiers. Acknowledge only according to the documented durability guarantee. If processing is asynchronous, persist before acknowledgement when loss is unacceptable. Deduplicate using scoped event IDs; handle out-of-order events and reconciliation. Use secret rotation with documented overlap if needed.

### Synchronization and failure recovery

```mermaid
flowchart TD
    T[Authorized trigger or schedule] --> LOCK[Acquire scoped sync lease]
    LOCK --> FETCH[Fetch bounded remote page]
    FETCH --> MAP[Validate and translate records]
    MAP --> TX[Apply idempotent owner transaction]
    TX --> CUR[Persist checkpoint with committed changes]
    CUR --> MORE{More pages?}
    MORE -->|Yes| FETCH
    MORE -->|No| DONE[Record successful completion]
    FETCH -->|Failure| FAIL[Record failure and retry if safe]
    TX -->|Failure| FAIL
    FAIL --> RESUME[Resume from committed checkpoint]
```

Persist cursors/checkpoints only after associated changes commit. For remote writes and local state, document ambiguous outcomes and reconciliation. Use transactional outbox/inbox only when durability is required; at-least-once delivery means consumers must tolerate duplicates. Never claim exactly-once behavior across arbitrary systems. Provide a dry-run for destructive or large changes when feasible, explicit cancellation, bounded retry, operator replay and reconciliation. Dead-letter records must have controlled access, retention and replay policy.

Test with a local fake or approved sandbox, never an unapproved production endpoint. Cover invalid signatures, duplicates, out-of-order events, partial pages, rate limits, credential expiry, timeouts, ambiguous remote mutations, changed schemas and restart/resume. Include integration-specific runbooks and compatibility evidence. An unavailable integration must not block unrelated Core/Admin operations.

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
- Scaling: use the Standalone Deployment and Scaling Engineering sections as the normative baseline. High availability and multi-instance operation are optional future capabilities, not additional package types or default implementation tasks.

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

### Executable Module containment and resource policy

For trusted external executables, use an explicit execution identity, approved binary digest, private authenticated RPC endpoint, minimal environment, controlled working directory, scoped file access, bounded process count, resource budgets and a supervisor with restart backoff. Never pass the entire Core environment or database superuser credentials to a Module. Treat a signed executable as attributable, not inherently safe.

If untrusted execution is explicitly required, select and validate a real isolation boundary: separate OS identities plus appropriate filesystem/network isolation and mandatory access controls, or a suitably hardened container/VM/sandbox. On Linux, evaluate cgroups v2 for resource enforcement, namespaces, seccomp and AppArmor/SELinux where available. None is a complete sandbox alone. Deny unnecessary syscalls, mounts, capabilities and egress; test attempted cross-Module access, credential access, process escape and resource exhaustion. Do not promise isolation from malicious in-process Go code. Unsupported hosts must reject the restricted execution mode rather than silently downgrade it. Document residual risk and patching responsibility.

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

For standalone production, retain at least one protected recovery copy outside the host failure domain. Define a consistent recovery set for database, uploaded files, configuration, package artifacts/versions and required cryptographic recovery material; document snapshot/quiesce or reconciliation method. Use PostgreSQL logical backup or physical backup/WAL recovery according to agreed RPO/RTO and database size. Test recovery onto a clean replacement host using only documented artifacts and secrets. Verify integrity, ownership, local admin login, permission enforcement, Module/Theme versions and representative data. Record elapsed recovery time, backup age, failures and follow-up actions. A backup on the same disk is not disaster recovery.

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

## Repository Structure — Ownership and Technical Layers

Use normal Go conventions and a single repository initially. Organize by ownership first, then by technical responsibility within an owner. Backend is Go application behavior; Frontend and API are adapters. Avoid a top-level layer-only layout that spreads one Module across unrelated global packages.

```text
project/
  cmd/app/                       # composition and executable
  internal/
    bootstrap/                   # wiring and lifecycle
    core/                        # identity, config, registry, package/runtime policies
    admin/                       # management use cases and adapters
    httpserver/                  # shared HTTP middleware, routing and transport
    modules/                     # registry adapters and built-in functional slices
      <module-id>/               # real product module only
        service/                 # application behavior
        domain/                  # only if domain complexity warrants it
        store/                   # owner-scoped persistence
        http/                    # owner HTTP adapters
        integration/             # private external adapters if needed
        migrations/
    themes/                      # validation, resolution and renderer integration
  sdk/                           # public Go contracts; separately versioned if needed
    module/
    contracts/
  protocol/module/v1/            # canonical protobuf and generated stubs
  api/                           # OpenAPI contracts and compatibility fixtures
  web/
    admin/
    application/
    components/
    templates/
    styles/
    assets/
  migrations/core/
  themes/builtin/
  docs/
    architecture/
    adr/
    development/
    api/
    administration/
    operations/
    security/
  tests/                         # cross-owner contract, integration and e2e fixtures
  deploy/                        # actual supported deployment definitions
  go.mod
  go.sum
  README.md
  SECURITY.md
  CHANGELOG.md
```

This is a conceptual reference, not a directory creation checklist. Do not create empty packages, fictitious Modules or redundant wrappers. Keep unit tests next to code. Module-owned UI assets and API fragments may live with their owner and be composed into the shared shell/catalog. Core must not import optional Module internals except explicit composition wiring in the entry point; Modules may import only supported public contracts of other owners. External Modules have their own repository and release lifecycle when independently distributed.

Enforce Go internal boundaries and architecture import checks in CI. Keep generated files identifiable and reproducible. Do not place shared business logic in a generic utils package. If a separate frontend build is justified, document its source, build output, versioning, API compatibility and deployment; do not assume a second runtime service is required.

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

Publish a support and compatibility matrix for Core, SDK/RPC, manifest schemas, Module/Theme versions, Go build targets, PostgreSQL versions and supported deployment methods. Define supported upgrade paths, deprecation notice, end-of-support dates or policy, security patch eligibility and removal criteria. Do not invent an LTS promise without maintenance capacity. Test upgrades from every advertised source version or explicitly document required intermediate releases. Treat executable rollback, configuration rollback and database recovery as separate operations; mixed-version operation is unsupported until verified.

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

For the standalone reference deployment, document PostgreSQL initialization, least-privilege application/migration roles, supported major versions, connection budgets, maintenance and backup/restore. Do not run Core with a database superuser. Use migration locking and verify schema state before serving. Define storage growth, index and retention policy, and database major-version upgrade separately from application updates. Do not add read replicas, partitioning or sharding before a measured need and a consistency design.

## Frontend Engineering — Application Shell, UI/UX and Design System

Default to server-rendered HTML with Go html/template, local CSS and progressive enhancement. Use HTMX or focused JavaScript only where useful. A separately built SPA or rich client is an option when actual interactions justify it; record the trade-off in an ADR. Keep UI delivery, business behavior and Theme customization separate. Do not expose arbitrary runtime executable frontend code merely to make Modules installable.

### Frontend structure and responsibilities

| Part | Responsibility |
|---|---|
| Application shell | Shared layout, navigation, breadcrumbs, account menu, content regions |
| Page adapter | Load authorized view model and map form actions to application use cases |
| Component library | Accessible tables, forms, dialogs, status, feedback and common interactions |
| Design tokens | Color, typography, spacing, radius, elevation and motion |
| Theme | Allowed token/asset/template overrides with safe fallback |
| Module contribution | Declared navigation, pages, actions, settings, view models and approved components |
| Admin shell | Trusted management experience independent of optional Theme/Module failures |

Use semantic HTML and predictable navigation. Browser state should be limited to presentation, temporary form input and interaction state. The server remains authoritative for identity, permissions and persisted business data. Keep URL state for shareable filters and pagination where appropriate. Do not make every page a client-side app.

```mermaid
flowchart TD
    SHELL[Shared application shell] --> NAV[Permission-aware navigation]
    SHELL --> PAGE[Registered page]
    PAGE --> VM[Authorized typed view model]
    VM --> COMPONENT[Shared UI components]
    TOKENS[Theme design tokens] --> COMPONENT
    COMPONENT --> HTML[Accessible HTML]
    HTML --> FORM[User action or form]
    FORM --> SERVICE[Application use case]
    SERVICE --> VM
```

### UI quality requirements

- Define a coherent design system before building many pages. Prefer a restrained palette, consistent spacing, typography hierarchy and clear interaction states over decorative gradients, arbitrary shadows or generic card grids.
- Design real workflows: list/detail/edit, search/filter, confirmation, progress, empty, loading, error, unavailable, permission-denied and success states as applicable. Never populate fake production data or display a control that does not work.
- Use accessible names, labels, focus management, keyboard navigation, visible focus, sufficient contrast, semantic landmarks and reduced-motion support. Target WCAG 2.2 AA when appropriate and verify applicable criteria rather than claiming conformance from automated checks alone.
- Support responsive layouts, long strings, localization, time zone and locale formatting. Use stable translation keys; do not concatenate translated fragments. Store timestamps unambiguously.
- Validate on the server and give actionable field-level feedback; preserve safe input on errors. Protect mutations with CSRF when cookie-authenticated. Require clear confirmation for irreversible operations; disable duplicate submission without relying on the client for idempotency.
- Never put secrets, private data, permission rules or internal configuration in client bundles. Use context-aware escaping, restrictive CSP, safe URLs and trusted asset delivery. Avoid unsafe template bypass types for untrusted data.
- Keep assets local, versioned and cacheable with content hashes when appropriate. Sensitive authenticated pages must use appropriate cache policy. Do not require a public CDN for basic operation.

### Module frontend contract

A Module may contribute navigation, registered pages, forms, tables, contextual actions, Admin settings and named UI regions through versioned descriptors. Each descriptor references a permission, stable ID, registered operation, schema and permitted component. Core validates descriptors and renders them with the active Theme. Modules cannot take over protected routes, alter another owner's private UI or inject global scripts.

For rich trusted Module UI, use explicitly approved assets and a defined integration contract. If less-trusted UI is required, use a separate origin/sandbox and narrowly validated messaging; a same-origin iframe is not sufficient isolation. Document CSP, origin, storage, navigation and permissions. Do not introduce module federation or a frontend plugin build ecosystem without an actual requirement.

### Frontend verification

Test actual browser workflows with realistic fixtures, not only component snapshots. Verify login/logout, session expiry, keyboard use, responsive layouts, form validation, permissions, Module enable/disable, Theme switch and embedded Admin fallback. Measure page latency, payload and asset size under agreed budgets. Use automated accessibility checks plus manual checks of critical flows. Keep UI and API contract tests aligned.

## Data Architecture, Privacy and Consistency

Retain the existing owner-specific storage and migration rules. Create an actual data catalog for the product: owner, purpose, sensitivity, source of truth, schema, lifecycle, retention, access, backup and deletion obligations. Use the PostgreSQL Data Model section as a proposed reference for already required platform capabilities. Produce actual project ER diagrams only for selected entities; do not invent a universal data model for unspecified business functionality.

Define transaction boundaries and invariants. Use database constraints for uniqueness, references and integrity where appropriate; do not rely solely on UI validation. Choose isolation/locking deliberately for concurrent writes. Use parameterized queries, bounded result sets, indexes justified by query plans and migration tests. Avoid cross-owner cascades that make uninstall or recovery unsafe.

For cross-owner workflows, prefer explicit synchronous contracts when one operation suffices. Where a distributed workflow is required, define state, compensations, idempotency and reconciliation; do not pretend remote writes roll back with a local transaction. Use an outbox only for required durable delivery. Cache only measured bottlenecks; define invalidation, authorization and stale-data behavior.

Classify sensitive data, minimize collection and logs, enforce retention and deletion policies, document export/access rights and backups containing deleted data. If multitenancy is required, decide isolation model and enforce tenant scope at every relevant boundary; do not add tenant complexity to a single-tenant product without a requirement. Never claim legal compliance solely because a control exists.

## PostgreSQL Data Model — ER Diagrams and Schema Engineering

The following diagrams are proposed logical reference models for the platform capabilities already defined in this recipe. They are not existing tables, a complete physical schema, or instructions to implement optional capabilities without requirements. Derive the actual SQL schema from the selected scope and ADRs. Keep Core, Admin, Modules and Themes as the four ownership areas; Admin uses Core management services and does not own a duplicate identity or package database.

### SQL01 — Database ownership and access boundaries

```mermaid
flowchart TB
    A[Admin / Frontend / REST API] --> C[Core application services]
    B[Trusted built-in Module] --> C
    E[External Module process] -->|Scoped RPC| C
    C -->|Core runtime role| CORE
    B -->|Owned data access| MA
    E -->|Optional restricted DB role| MB
    MIG[Authorized migration runner] -->|Scoped DDL privileges| CORE
    MIG -->|Scoped DDL privileges| MA
    MIG -->|Scoped DDL privileges| MB
    subgraph DB[One PostgreSQL database by default]
        CORE[(Core schema)]
        MA[(Module A schema)]
        MB[(Module B schema)]
    end
    C -->|Authorized public contracts| B
```

Module A and B are abstract ownership boundaries, not proposed business Modules. Schema names are illustrative. Schemas organize data and enable grants; they are not security sandboxes by themselves. Trusted built-in Modules sharing a process or privileged connection cannot be isolated by naming conventions. External Modules must not receive Core database credentials. Prefer authorized RPC for shared data; use dedicated database identities only when justified. Separate runtime DML roles from migration/DDL roles, revoke unnecessary PUBLIC privileges, constrain search_path and qualify identifiers. Use a distinct owner role where appropriate; do not make ordinary runtime roles table owners or superusers. Do not expose PostgreSQL publicly by default.

### SQL02 — Core identity and role-based authorization

```mermaid
erDiagram
    USERS ||--o{ USER_GROUPS : joins
    GROUPS ||--o{ USER_GROUPS : contains
    USERS ||--o{ USER_ROLES : receives
    ROLES ||--o{ USER_ROLES : assigned
    GROUPS ||--o{ GROUP_ROLES : receives
    ROLES ||--o{ GROUP_ROLES : assigned
    ROLES ||--o{ ROLE_PERMISSIONS : grants
    PERMISSIONS ||--o{ ROLE_PERMISSIONS : included
    USERS {
        uuid id PK
        text username_normalized UK
        text status
        timestamptz created_at
    }
    GROUPS {
        uuid id PK
        text name UK
    }
    ROLES {
        uuid id PK
        text key UK
    }
    PERMISSIONS {
        text key PK
        text owner_key
    }
    USER_GROUPS {
        uuid user_id PK, FK
        uuid group_id PK, FK
    }
    USER_ROLES {
        uuid user_id PK, FK
        uuid role_id PK, FK
    }
    GROUP_ROLES {
        uuid group_id PK, FK
        uuid role_id PK, FK
    }
    ROLE_PERMISSIONS {
        uuid role_id PK, FK
        text permission_key PK, FK
    }
```

Composite primary keys prevent duplicate assignments. Direct user roles are optional if group-only RBAC satisfies the product. UUIDs are a proposed stable opaque identifier choice, not a requirement to use UUIDs for every table. The permission key is namespaced and stable; owner_key is validated by the permission registry, not an unrestricted grant. Define normalization, uniqueness and deletion policy explicitly. Enforce current account status and effective permissions in server-side use cases; group membership alone is not object-level authorization. Prevent unauthorized role escalation and concurrent removal of the final usable local administrator through transactional invariants and tests.

### SQL03 — Authentication, sessions and credentials

```mermaid
erDiagram
    USERS ||--o| PASSWORD_CREDENTIALS : has
    USERS ||--o{ SESSIONS : authenticates
    USERS ||--o{ ACCOUNT_ACTION_TOKENS : receives
    USERS ||--o{ EXTERNAL_IDENTITIES : links
    USERS ||--o{ MFA_CREDENTIALS : enrolls
    USERS {
        uuid id PK
    }
    PASSWORD_CREDENTIALS {
        uuid user_id PK, FK
        text password_hash
        timestamptz changed_at
    }
    SESSIONS {
        uuid id PK
        uuid user_id FK
        bytea token_digest UK
        timestamptz expires_at
        timestamptz last_seen_at
        timestamptz revoked_at
    }
    ACCOUNT_ACTION_TOKENS {
        uuid id PK
        uuid user_id FK
        bytea token_digest UK
        text purpose
        timestamptz expires_at
        timestamptz consumed_at
    }
    EXTERNAL_IDENTITIES {
        uuid id PK
        uuid user_id FK
        text issuer
        text subject
    }
    MFA_CREDENTIALS {
        uuid id PK
        uuid user_id FK
        text method
        timestamptz enrolled_at
    }
```

Local password credentials are optional per user, but local administrative recovery remains mandatory. External identity and MFA tables are conditional. Enforce UNIQUE (issuer, subject) for OIDC; other federation methods require their own stable identity mapping. Do not link identities solely by email. Password hashes use a supported adaptive hashing format; session and action tokens store non-recoverable digests, not bearer secrets. Consume action tokens atomically, verify purpose and expiry, and revoke affected sessions according to policy. MFA storage is method-specific: WebAuthn public credential data, encrypted TOTP secrets and hashed recovery codes must not be conflated into a plaintext generic secret column. A credential ID, status and method-specific data/constraints must be defined in the physical model if implemented.

### SQL04 — Optional service accounts and API tokens

```mermaid
erDiagram
    SERVICE_ACCOUNTS ||--o{ SERVICE_ACCOUNT_ROLES : receives
    ROLES ||--o{ SERVICE_ACCOUNT_ROLES : assigned
    SERVICE_ACCOUNTS ||--o{ SERVICE_API_TOKENS : owns
    SERVICE_API_TOKENS ||--o{ SERVICE_TOKEN_SCOPES : limits
    PERMISSIONS ||--o{ SERVICE_TOKEN_SCOPES : references
    SERVICE_ACCOUNTS {
        uuid id PK
        text name UK
        text status
    }
    ROLES {
        uuid id PK
    }
    PERMISSIONS {
        text key PK
    }
    SERVICE_ACCOUNT_ROLES {
        uuid service_account_id PK, FK
        uuid role_id PK, FK
    }
    SERVICE_API_TOKENS {
        uuid id PK
        uuid service_account_id FK
        bytea token_digest UK
        timestamptz expires_at
        timestamptz revoked_at
    }
    SERVICE_TOKEN_SCOPES {
        uuid token_id PK, FK
        text permission_key PK, FK
    }
```

Implement only if noninteractive API access is required. Token permissions are the intersection of explicitly granted token scope and current account permissions; empty scope denies by default. Human personal tokens, if required, must have an explicit human owner and equivalent scope checks. Module execution identity is distinct from human and service-account identity. Never implement an unconstrained polymorphic owner ID that bypasses referential integrity.

### SQL05 — Shared package registry, Module and Theme lifecycle

```mermaid
erDiagram
    PACKAGES ||--o{ PACKAGE_RELEASES : has
    PACKAGES ||--o| MODULES : specializes
    PACKAGES ||--o| THEMES : specializes
    PACKAGES ||--o| INSTALLATIONS : installed_as
    PACKAGE_RELEASES ||--o| INSTALLATIONS : selected_release
    PACKAGE_RELEASES ||--o{ RELEASE_DEPENDENCIES : declares
    PACKAGES ||--o{ RELEASE_DEPENDENCIES : required_package
    PACKAGES ||--o{ PACKAGE_OPERATIONS : history
    THEMES o|--o{ THEMES : parent_of
    PACKAGES {
        text id PK
        text type
    }
    PACKAGE_RELEASES {
        uuid id PK
        text package_id FK
        text version
        text manifest_digest
        text artifact_digest
    }
    MODULES {
        text package_id PK, FK
        text runtime_mode
    }
    THEMES {
        text package_id PK, FK
        text parent_id FK
    }
    INSTALLATIONS {
        text package_id PK, FK
        uuid release_id FK
        text lifecycle_state
    }
    RELEASE_DEPENDENCIES {
        uuid release_id PK, FK
        text required_package_id PK, FK
        text version_constraint
        boolean optional
    }
    PACKAGE_OPERATIONS {
        uuid id PK
        text package_id FK
        text operation
        text state
        timestamptz started_at
        timestamptz finished_at
    }
```

This is one possible normalized model, not a requirement for seven independent services. Enforce package type = module or theme, exactly one matching subtype for each registered package, and UNIQUE (package_id, version). Use a composite foreign key or equivalent enforced invariant so an installation cannot select another package's release. Dependency target IDs can reference catalog entries that are not installed; reject unresolved required dependencies and incompatible versions at activation. A catalog entry is not proof of installation. Theme parent selection and compatibility must be validated against the selected release; a nullable parent_id is illustrative and may instead be derived from immutable release metadata. Reject dependency and Theme inheritance cycles. Keep installed/enabled state separate from observed process health. Store immutable manifest metadata and artifact digests; do not execute or expose an artifact based solely on a database row. Uninstallation removes active installation state without implicitly deleting Module-owned data or operation history. Built-in packages can use the same registry without requiring an external executable artifact.

### SQL06 — Configuration, migrations and audit records

```mermaid
erDiagram
    DATA_OWNERS ||--o{ SCHEMA_MIGRATIONS : owns
    DATA_OWNERS ||--o{ SETTINGS : owns
    DATA_OWNERS ||--o{ AUDIT_EVENTS : emits
    DATA_OWNERS {
        text key PK
    }
    SCHEMA_MIGRATIONS {
        text owner_key PK, FK
        text version PK
        text checksum
        timestamptz applied_at
    }
    SETTINGS {
        text owner_key PK, FK
        text key PK
        jsonb value
        bigint revision
        timestamptz updated_at
    }
    AUDIT_EVENTS {
        uuid id PK
        text owner_key FK
        text actor_kind
        text actor_ref
        text action
        text target_ref
        text outcome
        timestamptz occurred_at
    }
```

DATA_OWNERS is a conceptual stable owner registry (Core or Module); it can be represented by an existing registry instead of another table. Admin uses Core-owned management operations. Preserve owner/migration history after package uninstall. Record only successfully applied transactional migrations in the applied history; maintain a separate durable operation journal for interrupted or nontransactional operations where required. Do not edit historical checksums. Settings are typed and schema-validated by their owner; JSONB is appropriate for bounded configuration, not a replacement for relational business tables. Secrets use protected references or encrypted storage under an explicit key policy, not unrestricted JSONB. Revision checks can prevent lost updates. Audit actor/target references may be immutable snapshots rather than live foreign keys so retention and account deletion do not destroy history; minimize personal data and never store credentials in audit records. Define retention and restricted write/read roles.

### SQL07 — Migration and schema publication sequence

```mermaid
sequenceDiagram
    participant O as Authorized operator
    participant C as Core lifecycle manager
    participant P as PostgreSQL
    participant M as Scoped migration runner
    O->>C: Request install or upgrade
    C->>C: Verify package and compatibility
    C->>P: Acquire maintenance ownership
    C->>P: Read owner migration history
    C->>C: Check backup, schema and migration plan
    C->>M: Apply approved pending migrations
    M->>P: Execute scoped DDL and record history
    alt All checks succeed
        C->>C: Validate and publish new active state
        C->>P: Release maintenance ownership
        C-->>O: Report verified result
    else Failure or interrupted operation
        C->>C: Keep unavailable state or reconcile safely
        C->>P: Record recoverable operation state
        C-->>O: Report failure and recovery requirements
    end
```

The sequence is conceptual; the actual transaction boundaries, lock lifetime and release/recovery behavior must be documented. A PostgreSQL transaction cannot atomically commit filesystem changes or external side effects. Use staged artifacts and a durable journal; reconcile on restart. Do not activate a new version after failed migrations or assume old code remains compatible after committed schema changes. Release ownership on safe completion/failure; session-level locks also disappear on connection loss, which must be handled explicitly.

### Physical SQL design and verification requirements

- Maintain a conceptual ERD, a logical ERD with cardinality and optionality, and a physical PostgreSQL schema derived from reviewed migrations. Split diagrams by owner/domain rather than drawing an unreadable all-table graph.
- Document schema-qualified table/column names, PostgreSQL types, primary/foreign keys, unique/check/not-null constraints, defaults, indexes, foreign-key delete/update behavior, grants, data classification and retention. Use explicit constraints for invariants; choose UUID, identity/bigint or natural keys based on actual access patterns. Use timestamptz for instants; distinguish dates and local civil times.
- Prefer normalized relational models for identity, authorization, package lifecycle and owned business data. Use JSONB for validated flexible metadata only when appropriate. Do not use generic EAV as the default. Do not store plaintext passwords, bearer tokens or secret keys in ordinary records.
- Index frequently queried foreign keys and access paths when justified; PostgreSQL does not automatically index referencing FK columns. Primary/unique constraints already create supporting unique indexes. Verify index choices using representative query plans, write costs and actual data volumes. Use explicit stable pagination and bounded queries.
- Choose transaction isolation and locking for each invariant; use constraints, atomic updates, optimistic revisions or row locks where appropriate. Handle serialization/deadlock retries only when safe. Define lock order and timeout budgets. Test concurrent bootstrap, last-admin protection, role changes, token consumption and package activation.
- Avoid cross-Module private-table foreign keys by default. If a deliberately shared reference is required, define its public contract, ownership, retention and uninstall behavior. No cascading deletion across ownership boundaries without an approved explicit policy. Do not introduce multi-tenancy, partitioning, replicas or sharding without a requirement and design.
- Keep versioned migrations as the authoritative physical schema; generate or verify diagrams against a migrated disposable PostgreSQL instance. Maintain a schema snapshot or data dictionary for review, not a second hand-maintained schema authority. Use Mermaid ER diagrams in Markdown; optionally generate DBML or SVG from the same verified schema. Never include production data or secrets in generated documentation.
- Test migrations on empty and supported previous schemas, with representative volume, permissions, lock timeouts, failure recovery and backup/restore. Verify runtime roles cannot perform unauthorized DDL or access other owners' data. Document destructive changes, data backfills, compatibility windows and rollback limits.
- For each real Module, require its own ERD, owned migrations, table/column dictionary, query/index review, access model and retention/backup/uninstall policy when it persists data. Modules without persistent data explicitly declare that fact.
- Do not implement all illustrative tables merely to match a diagram. Optional identity methods, service accounts, package catalogs and advanced audit storage are implemented only when justified. Replace these reference diagrams with the actual project-specific model as implementation progresses.

## Security Architecture and Verification

Use the existing authentication, session, RBAC and trust rules as mandatory foundation. Add a threat model before implementing sensitive boundaries. Identify assets, actors, entry points, trust transitions, abuse cases, mitigations and verification. Include browser/API, package ingestion, Module execution, integrations, database, backups, CI and operator access.

```mermaid
flowchart LR
    NET[Untrusted clients and webhooks] --> EDGE[HTTP validation and authentication]
    EDGE --> AUTH[Server-side authorization]
    AUTH --> APP[Owned application operations]
    APP --> DB[(Scoped persistence)]
    PKG[Untrusted package input] --> VERIFY[Metadata, integrity and trust validation]
    VERIFY --> EXEC[Approved execution boundary]
    EXEC <-->|Authenticated scoped RPC| APP
    APP --> OUT[Approved outbound adapter]
    OUT --> EXT[External trust domain]
```

Select a versioned OWASP ASVS baseline and applicable requirements according to actual risk. Record requirement ID, applicability, implementation, verification evidence and gaps. Use NIST SSDF as guidance for secure development, vulnerability response and release practices. Never claim certification or full compliance without the required independent evidence.

Use established password hashing, session, TLS and federation libraries; do not invent cryptography. Protect secret storage and rotation, privileged operations, account recovery and emergency access. Validate token audience, issuer, expiry and scope where relevant. Audit authorization denials and privileged changes proportionately without exposing sensitive data. Test object-level and function-level authorization, CSRF, XSS, SQL injection, SSRF, unsafe package extraction, replay and resource exhaustion. Separate threat mitigations from operational assumptions.

### Production security baseline and response

Maintain an inventory of privileged interfaces, trust roots, credentials, package publishers, dependencies and sensitive data. Use deployment-specific TLS policy, secure defaults, least-privilege database roles, restrictive file permissions, explicit CORS/CSRF policy and server-side authorization. Enforce upload and archive expansion limits, outbound destination restrictions for user-controlled integrations, safe redirect handling and request limits. Treat authentication and authorization changes as high-risk changes. Prefer MFA for production administrators; any exception must be an explicit risk decision, not a hidden bypass.

Define key/secret rotation, compromise and recovery procedures for session signing/encryption material, API tokens, Module RPC credentials, database credentials and package-signing keys as applicable. Document whether rotation invalidates sessions or requires maintenance; verify recovery without disclosing secrets. Define audit retention, restricted access, tamper resistance proportional to risk and time synchronization. Do not promise immutable audit logs if operators can alter them.

Maintain a security contact, vulnerability intake and triage process, severity-based remediation targets agreed by the owner, supported-version policy, coordinated disclosure and incident runbooks. Include containment (disable compromised Modules/revoke credentials), evidence preservation, known-good artifact verification, recovery and post-incident review. Never automatically delete evidence or claim legal compliance.

## Operational Architecture and Reliability

Start with the documented single-instance deployment. Describe actual ingress/TLS termination, process identity, network boundaries, database connection, package storage, configuration sources, backups and recovery. No Kubernetes, external broker or observability cluster is mandatory. Document capacity limits and availability consequences of single-instance deployment.

```mermaid
flowchart TB
    CLIENT[Browser and API client] --> TLS[HTTPS ingress]
    TLS --> APP[Go application service]
    APP --> DB[(PostgreSQL)]
    APP --> DISK[(Persistent package and asset storage)]
    APP <-->|Private RPC| MOD[Optional supervised Module]
    APP --> LOG[Structured logs and health]
    DB --> BACKUP[Verified backup storage]
    DISK --> BACKUP
    OP[Authorized operator] --> APP
    OP --> LOG
```

Define startup order, readiness, liveness and graceful shutdown. Readiness represents mandatory service availability; optional Module failures should be visible without automatically taking Core offline. Use bounded connection pools, concurrency, queues, request sizes and deadlines. Implement backpressure and graceful degradation where justified.

Choose a small number of user-relevant SLIs and agreed SLOs, such as successful authorized requests, latency, sync freshness or recovery. Document numerator, denominator, window, exclusions and measurement source. Do not invent a 99.9% target or promise zero downtime. Measure actual workload and failure behavior before claiming capacity. Use structured logs, metrics and correlation IDs; distributed traces via OpenTelemetry are optional when cross-process diagnosis justifies them. Never put secrets or unbounded user IDs into metric labels.

Provide operator runbooks for failed startup, database outage, bad migration, Module crash, integration outage, credential compromise, package verification failure and restore. Define escalation, diagnosis, safe actions and recovery validation. Test backup restoration in an isolated environment against agreed RTO/RPO. Distinguish data rollback from executable rollback. Document supported upgrade paths, maintenance windows and known downtime.

## Standalone Deployment — Reference Runtime and Operator Contract

Standalone is the default supported topology, including for production when the agreed availability and capacity objectives permit it. It is not a reduced demo mode. Use the same binary, Core contracts, Admin, Module lifecycle, Themes, security rules and data model across development and production. Native and container installations are packaging choices, not separate platform architectures.

### Runtime topology and ownership

```mermaid
flowchart TB
    U[Browser / API client] --> E[HTTPS ingress]
    subgraph H[One standalone Linux host]
        E --> A[One active Go Core: Admin, built-in Modules, Themes]
        A --> P[(PostgreSQL)]
        A --> F[(Persistent packages, assets and uploads)]
        A <-->|Scoped local RPC| M[Optional supervised external Modules]
        A --> L[Logs, metrics and health]
    end
    P --> B[Protected backup destination outside host failure domain]
    F --> B
```

- One active Core per installation and database namespace. Do not run multiple replicas against the same state until the scale-out gate has passed. Use an installation identity and an appropriate process/DB lock with explicit loss-of-lock behavior to prevent accidental concurrent Core startup and concurrent maintenance. A local PID file alone cannot protect a shared database.
- PostgreSQL is a separate process/service; it can run locally or on a deliberately configured remote server. Document the additional network and availability dependency if remote. Never expose the database, Module RPC or management diagnostics to the public Internet by default.
- Embedded fallback assets and local runtime packages must work without CDN access. No remote activation, telemetry, licensing or package download may be a hidden prerequisite for local startup. Explicitly enabled external integrations may need connectivity.
- Keep state out of the executable and disposable container filesystem. Define separate configuration, secret, persistent, cache, temporary and log locations; document ownership, permissions, quotas, backup inclusion and upgrade behavior.
- Use one ingress boundary: a documented reverse proxy or native TLS. Bind the backend to loopback/private interfaces where appropriate. Trust forwarded client IP and scheme only from configured proxies; reject spoofed forwarding headers. Use explicit public base URL, allowed hosts and secure cookie settings. Do not trust arbitrary Host headers or publish development/debug endpoints.
- Run Core, database and external executable Modules with least privilege; no root runtime, privileged container or Docker socket by default. Restrict writable paths and egress as appropriate. Separate package installation privilege from ordinary application access.
- A single host is a single failure domain. Restart policies improve process recovery, not host availability. Backups must survive loss of the host. A standby restore procedure is not automatic failover.

### Supported installation methods and preflight

Provide a native Linux service (systemd or equivalent) and/or an OCI image with a documented Compose reference, according to the supported distribution matrix. Maintain one authoritative configuration schema and identical lifecycle semantics. Do not make Docker mandatory for native deployments. Use pinned release artifacts and database versions; never use an unreviewed latest tag in production.

Before any installation or upgrade, validate supported OS/architecture, binary integrity, PostgreSQL version/credentials/privileges, schema state, paths and ownership, free disk space/inodes, port conflicts, TLS/proxy configuration, time synchronization, required secrets, resource limits and package compatibility. Separate warnings from blocking failures. Preflight must not perform destructive changes. Offer machine-readable output and actionable operator diagnostics. Document how to initialize an empty database versus attach an existing installation; never initialize or wipe a nonempty database implicitly.

Provide documented install, configure, start, stop, restart, status, validate-config, upgrade, backup, restore and uninstall procedures. Names are conceptual until the CLI exists. Support noninteractive setup with secrets passed through protected files or equivalent, not shell arguments or logs. Setup must be repeat-safe, must not recreate administrators, and must fail safely after interruption. Never ship a universal default password. Verify clean installation and restart from the actual release artifact, not only from a developer checkout.

For systemd, document service user/group, dependencies, working directory, restart backoff, stop timeout, resource limits and compatible hardening options. For containers, document non-root UID/GID, health checks, persistent volumes, secret injection, graceful stop, image digests, resource limits and backup ownership. Avoid claiming a read-only root filesystem or hardening flag works until tested with the actual runtime.

### Lifecycle and failure handling

Define startup order: validate configuration and secrets; acquire installation/maintenance ownership; check storage and schema compatibility; initialize required Core services; load validated package state and fallback Theme; start enabled Modules in dependency order; start workers; mark ready. Migrations use the existing controlled migration policy; do not silently run destructive migrations during routine restart.

Define a bounded shutdown deadline: mark unready, stop admitting new work, drain or cancel requests, stop claiming jobs, persist or release recoverable work, stop Modules in reverse dependency order, flush essential audit state, close DB and release ownership. Handle SIGTERM and forced termination. Recover interrupted lifecycle operations from durable state rather than relying on shutdown hooks.

If PostgreSQL is unavailable, fail closed for authentication and authorization, report not ready, and recover or restart with bounded backoff. If an optional Module fails, isolate its routes/jobs and show its real status; do not crash Core or restart endlessly. If disk space is exhausted, reject unsafe writes, package installs and uploads with actionable errors; preserve recovery access where possible. Document behavior for expired certificates, missing secrets, invalid configuration, broken packages, clock skew and partial restores.

### Offline and air-gapped operation

Core startup and normal local administration must not require Internet access. When full air-gapped installation is required, provide a verified bundle containing the selected binaries/images, database installation prerequisites or images, Modules, Themes, manifests, signatures/checksums, trusted verification material, SBOM, compatibility notes and offline instructions. Distinguish runtime offline support from an offline source build. Pin dependencies and test bundle installation and upgrade with network egress blocked. Document how security advisories, trust-root updates and revocations are transferred offline; do not claim real-time revocation checks in disconnected environments.

## Scaling Engineering — Vertical First, Evidence Before Scale-Out

Scaling is an architectural quality, not a requirement to deploy multiple servers. Preserve clear ownership and contracts so the platform can grow; do not implement distributed coordination, shared caches or worker clusters in the initial foundation merely to anticipate future load.

### Workload and capacity model

For the actual product, record target and peak active users, concurrent requests, request mix, reads/writes per second, database row counts and growth, file volume, integration rates, job arrival rates, job duration, retention, expected burst behavior and hardware/storage/network characteristics. Identify unknowns explicitly. Set measurable budgets for p50/p95/p99 latency, throughput, error rate, queue age, memory, CPU, database connections, disk space and recovery. No universal user-count or throughput guarantee.

Use a repeatable representative workload with synthetic or authorized sanitized data, realistic cardinality, cold/warm caches and relevant enabled Modules. Record version, commit, configuration, dataset, hardware, duration and results. Establish a baseline, identify bottlenecks, change one relevant factor, repeat and compare. Include peak and sustained loads, not only average throughput. Do not derive a capacity claim from a microbenchmark alone.

### Standalone scale-up and bounded concurrency

- Scale CPU, RAM and storage performance based on measured constraints. Account for PostgreSQL, Core, OS, external Modules, workers and backup activity competing on the same host.
- Tune Go runtime settings only when justified. Account for CPU quotas and GOMAXPROCS behavior in the selected Go version; use GOMEMLIMIT as a soft runtime memory target, not a hard process or container limit. Reserve memory for non-Go allocations, database and OS.
- Use explicit HTTP server read-header/idle/request deadlines, body limits, pagination, bounded response sizes and streaming where appropriate. Handle long-running requests separately with cancellation and appropriate timeout policy.
- Bound goroutines, in-flight RPC, worker concurrency, queue capacity, integration calls and per-identity/request resource consumption. Reject or defer overload with documented 429/503 behavior and Retry-After where appropriate. Use jittered bounded retries only for safe operations. Never create unbounded queues or retry storms.
- Use a measured PostgreSQL connection pool. Calculate the total connection budget across Core, Modules, jobs, maintenance and any future replicas; reserve administrative capacity. Set pool acquisition/query deadlines, statement and lock timeouts where appropriate. Monitor wait time, active connections, long transactions, deadlocks and replication lag only where replication exists.
- Optimize query shape, indexes, pagination, N+1 access, batch operations and transaction duration before introducing caches or another database. Use EXPLAIN (ANALYZE, BUFFERS) only on safe representative queries/environments; ANALYZE executes the statement. Consider autovacuum, bloat, WAL, retention and disk headroom.
- Apply per-Module resource budgets, RPC payload limits, timeouts, restart limits and backpressure. Trusted in-process Modules share Core resources; do not claim hard per-Module CPU/memory isolation in a shared Go process. Use separate supervised processes when measured isolation or resource control requires it.
- Schedule expensive maintenance, migrations, backup and import/export work with explicit concurrency and disk budgets. Avoid starvation of login, Admin and health functions. Prefer bounded batching and resumable operations for large datasets.
- Cache only demonstrated bottlenecks. Start with appropriate local bounded caches or HTTP caching; define key scope, size, expiry, invalidation, stale behavior and authorization. Never cache permission decisions indefinitely or leak user-scoped data through shared caches.

### Performance verification and observability

Use Go benchmarks, benchstat when useful, pprof, execution traces, race detection, fuzzing, database query statistics and a reproducible HTTP load generator (e.g. k6 or an equivalent). These are engineering tools, not mandatory runtime dependencies. Restrict pprof and diagnostic endpoints to authorized operators; profiles may contain sensitive information.

Measure latency percentiles, errors, request/worker saturation, goroutines, heap/RSS, GC, CPU, pool wait, database locks, I/O, queue age, package storage and Module restart rates. Keep metric cardinality bounded. Test baseline, ramp, burst, sustained/soak and recovery after overload. Exercise slow DB, unavailable Module, slow external service, cancellation, full queue, resource exhaustion and restart during work. Test with the production-equivalent artifact and configured resource limits.

Set project-specific acceptance thresholds before testing. Report actual results, limits, skipped cases and headroom assumptions. Treat an untested capacity target as a target, not a supported capacity.

### Optional horizontal scaling — explicit activation gate

Do not deploy multiple active Core replicas by default. If measured scale-up limits or an explicit availability requirement justify scale-out, create an ADR and a separate implementation/test milestone. The design must resolve all of the following before advertising support:

- Shared authoritative state for sessions, revocation, permissions, configuration, package registry and lifecycle operations; no security dependence on sticky sessions or process-local caches.
- Consistent access to immutable package versions, Theme assets and protected uploads, including atomic publication and verified digests. Use shared storage or a documented replication strategy only when needed.
- Coordinated first-run setup, migrations, package changes and scheduled singleton work using appropriate database transactions, locks or leases with fencing where stale ownership could cause damage. Define crash recovery and loss-of-lock behavior. Do not assume a distributed lock makes remote side effects exactly-once.
- Idempotent or deduplicated jobs and external side effects; lease expiry, retry limits, reconciliation and duplicate execution tests. Define worker placement and Module instance ownership.
- Cross-node invalidation or bounded consistency for configuration and authorization, with safe revocation semantics. Define mixed-version compatibility and rolling upgrade eligibility; maintenance windows remain valid when rolling upgrades are unsafe.
- Ingress health checks, drain, routing, request limits, database connection budget, per-node capacity, stateful dependency failures and network partition behavior. PostgreSQL remains a potential single point of failure unless its own redundancy is separately designed and tested.
- Prove concurrent bootstrap, migration and package operation safety; failover of work ownership; cross-node logout/revocation; consistent package activation; node loss and recovery; version skew; restore and overload. Define SLO/RTO/RPO and failure domains. No automatic failover or zero-downtime claims without evidence.

Horizontal scaling, HA and independent worker/Module placement are distinct decisions. A deployment can have multiple replicas without being highly available. Do not introduce Kubernetes, Redis, a broker, service discovery or a distributed filesystem unless the selected design demonstrates the need. If the gate is not met, document single-active-instance support and keep the standalone reference deployment authoritative.

## Engineering Governance and Delivery Quality

Use a lightweight, evidence-based delivery process inspired by Google code review, secure development and architecture decision records. Every significant change must state requirement, owner, design, security/data implications, compatibility, tests and operational impact. Review for correctness, simplicity, maintainability, concurrency, authorization, data integrity, failure behavior and documentation. Do not use line count or test coverage percentage alone as quality evidence.

### Quality gates

| Gate | Required evidence before passing |
|---|---|
| Requirements | Confirmed scope, non-goals, acceptance criteria, assumptions and unresolved blockers |
| Architecture | Context and component views, ownership, trust model, contracts and material ADRs |
| Implementation | Actual working use cases, formatting, static checks, unit tests and reviewed dependency boundaries |
| Integration | Real database tests where relevant, API/SDK compatibility, failure and lifecycle tests |
| Security | Applicable ASVS controls, threat mitigations, dependency/secret scans, negative authorization tests |
| UX | Critical end-to-end flows, accessibility and responsive checks |
| Release | Tested artifact, source revision, version, checksums, SBOM, migration/rollback notes |
| Operations | Deployment verification, health, backup/restore and runbooks as required |

Use risk-based gates: an optional capability not in scope is marked not applicable or deferred, not failed or falsely implemented. Critical failures block release. Document accepted residual risks with owner approval. Do not skip tests silently or fabricate results.

### Agent execution discipline

Inspect current repository and Git status before changes. Work in small coherent increments, preserve unrelated work and keep contracts/docs/tests synchronized. Reuse existing verified implementation rather than rewriting for style. Diagnose failures from evidence; after a repeated identical failure, change approach or report a blocker. Do not weaken tests, authorization, TLS or package validation to obtain a passing result. Respect project approval boundaries; no unapproved production deployment or destructive operations.

For each stage report requirement IDs, files changed, decisions, commands and actual results, skipped checks and reasons, residual risks, compatibility effects and next step. If using multiple coding agents, assign explicit ownership, avoid overlapping writes and integrate through reviewed commits. Parallel work is optional; do not introduce an agent framework as a runtime dependency.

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

### Supply chain and artifact integrity

Maintain an SPDX or CycloneDX SBOM for distributed artifacts, dependency/license inventory, pinned Go toolchain and dependency checksums, and documented third-party notices. Review dependency additions for maintenance, security, license and offline impact. Use protected CI credentials with least privilege, reviewed workflow changes and pinned third-party actions where applicable. Do not expose release secrets to untrusted pull requests.

Record build provenance linking source commit, toolchain, build configuration, CI identity and artifact digest; use an established attestation/signing mechanism when distribution trust requires it. Use SLSA as guidance, not an unverified level claim. Verify signatures against explicitly trusted keys and define key rotation/revocation, including offline verification policy. A checksum detects corruption but does not establish publisher authenticity. Test the actual published binary/image and package artifacts; do not label a build reproducible without comparison evidence. Document vulnerability response, artifact withdrawal and safe upgrade/recovery procedures.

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

### Standalone and scaling release test matrix

For every advertised standalone distribution, verify clean install, preflight failure, first setup, restart without reinitialization, persistent volumes/paths, non-root execution, proxy/TLS behavior, offline startup, upgrade from supported versions, interrupted upgrade recovery, backup restore on a clean host, and clean removal without implicit data deletion. Verify a second Core cannot accidentally operate on the same single-instance installation. Exercise DB outage/recovery, full disk or quota, invalid configuration, unavailable optional Module, bounded graceful shutdown and forced termination.

Use the Scaling Engineering workload and acceptance budgets to test bounded concurrency, memory/goroutine stability, DB pool saturation, queue backpressure, rate limits, large datasets and sustained operation. Add targeted Go fuzz tests for untrusted manifests, archive paths, parsers and protocol inputs. Run security and load tests only against authorized isolated environments. Report hardware, dataset, configuration, artifact version and actual results. Multi-instance/HA tests are mandatory only before claiming that capability, not a prerequisite for standalone release.

## Documentation — arc42-Inspired Architecture Description

Maintain one coherent architecture description alongside source. Use arc42 as a coverage checklist and C4 as a diagram method, not as mandatory bureaucracy. Scale the depth to risk and system complexity. This master prompt defines the recipe; each real project must produce its own factual architecture description.

| Section | Required content |
|---|---|
| 1. Introduction and goals | Purpose, stakeholders, scope, functional and quality goals |
| 2. Constraints | Technology, deployment, legal/security, organizational and offline constraints |
| 3. Context and scope | System boundary, actors, external systems and interfaces; C4 context |
| 4. Solution strategy | Ownership model, layers, default deployment and major trade-offs |
| 5. Building blocks | C4 containers/components, Core, Backend, Frontend, API, Admin, Modules, Integrations, Themes |
| 6. Runtime view | Critical request, login, package lifecycle, integration and failure sequences |
| 7. Deployment view | Actual processes, hosts, network/trust boundaries, data and recovery |
| 8. Cross-cutting concepts | Identity, authorization, data, API conventions, errors, UI, security and operations |
| 9. Architecture decisions | ADR index with accepted, proposed and superseded decisions |
| 10. Quality requirements | Prioritized measurable scenarios and verification |
| 11. Risks and technical debt | Known limitations, mitigations, owners and review dates |
| 12. Glossary | Consistent vocabulary, especially ownership vs layer vs package vs deployment |

Also maintain API contract, Module developer handbook, Theme guide, operator runbooks, migration/upgrade guide, test evidence and release notes where applicable. Maintain owner-specific ER diagrams, schema dictionary and migration-derived physical schema as defined in PostgreSQL Data Model. Use diagrams for real boundaries and runtime behavior; update them with the change that affects them. Do not draw every class. Keep one authoritative location per rule and link to it instead of copying conflicting versions.

ADR format: ID, title, status, date, context, constraints, considered alternatives, decision, rationale, positive/negative consequences, verification and superseding decision if any. Record important, risky or hard-to-reverse choices; not every small refactor.

Maintain a traceability table linking requirement IDs to design/ADR, owner, test and status. Distinguish proposed, implemented, verified, deferred and not applicable. A document, diagram or generated API description does not prove runtime behavior.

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

Produce the project-specific arc42-inspired architecture description, C4 context/container views, prioritized quality scenarios, threat model, data ownership map and ADRs for material choices. Establish the Backend/Frontend/API boundaries and Integration policy before adding functional Modules.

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

Add real business Modules defined by the actual product specification as complete vertical slices: owned use case, data, permission, API/UI contribution and integration adapter only where required. Verify each slice through its actual entry points and lifecycle. Use the Integration design record for real external dependencies.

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

Apply the standalone and scaling requirements throughout the stages: agree workload and resource budgets in Stage A; record single-active-instance topology, persistence, installation ownership and future scale-out constraints in Stage B; implement bounded HTTP/DB behavior, startup/shutdown and configuration preflight with Core; verify real standalone artifacts, backup/restore and security controls before production release. Establish a measured performance baseline before optimizing. Add horizontal scaling or HA as a separately approved milestone only after the scale-out gate is justified. Security and recovery are continuous requirements, not final-stage cleanup.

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

The minimum foundation includes a documented standalone installation path, validated configuration, persistent storage, safe first-run initialization, single-active-instance enforcement, bounded request/DB/worker behavior, graceful shutdown, health diagnostics and tested recovery. Before production use, establish actual resource and workload budgets, security baseline and supported upgrade path. Do not require multi-node operation, clustering, distributed queues or a marketplace to complete the standalone foundation.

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
- Backend use cases have one authoritative implementation shared by applicable UI, API, CLI and job adapters; transport code does not own business invariants.
- Frontend, API and Integration boundaries are documented, with verified contracts and no direct access to private data from the browser or external consumer.
- Each actual Integration has a named owner, scoped credentials, bounded failure behavior and a tested reconciliation strategy when required.
- Architecture views distinguish ownership, logical layers and deployment containers; measurable quality scenarios and material ADRs are maintained.
- Public HTTP contracts, if implemented, have validated OpenAPI descriptions and stable error semantics; breaking changes follow documented policy.
- Security verification, accessibility, operational recovery and release quality gates have evidence or explicit applicability/deferment decisions.
- Local login, logout, secure credential recovery, user/group/role management and session revocation operate without optional Modules.
- No Module can create a parallel identity or authorization system or bypass permission checks.
- User identity, service identity and Module execution identity are distinguishable.
- First-run setup cannot be re-entered on an initialized system, and the final usable local administrative identity is protected.
- Supported package operations are serialized, audited and recoverable after interruption; invalid contributions do not become active.
- A tested recovery procedure exists for credentials, configuration, packages and persistent data.
- The Admin UI shows real operational state and only supported actions.
- The repository contains explicit architecture, test, release and compatibility rules; optional capabilities are not marked as implemented before validation.

### Database model acceptance gates

- Actual ER diagrams and data dictionary match the selected schema and applied migrations; optional reference entities are not falsely reported as implemented.
- PK/FK/unique/check constraints, owner boundaries, grants, credential storage, deletion rules and critical transaction invariants are verified against PostgreSQL.
- Every persistent Module has documented data ownership, schema/migrations, access, retention and uninstall behavior; diagrams contain no production data or secrets.

### Standalone and scaling acceptance gates

- One supported standalone installation can boot, authenticate, administer, load compatible packages, restart and recover with PostgreSQL and no mandatory external infrastructure or Internet connection.
- A second active Core cannot accidentally mutate the same standalone installation; startup, migration and maintenance ownership are enforced.
- Native/container deployment documentation matches the actual tested artifacts, runtime permissions, configuration and persistent paths. No untested installation method is advertised.
- Resource limits, overload behavior, DB connection budgets and shutdown deadlines are documented and verified. Optional Module failure does not unnecessarily disable Core.
- Capacity claims include measured workload, hardware, dataset, versions and results; no arbitrary throughput or availability promise.
- Backup restore is tested on a clean environment with required data, package state and recovery secrets. Supported upgrade paths and downtime limitations are explicit.
- Release artifacts have integrity metadata, dependency/license inventory, SBOM and applicable provenance/signing evidence; security and compatibility policies identify actual supported versions.
- Multi-instance, rolling upgrades, HA and untrusted executable isolation are not claimed unless their separate verification gates pass. Deferred capabilities are clearly marked.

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
- gRPC Go: https://grpc.io/docs/languages/go/
- Protocol Buffers language guide: https://protobuf.dev/programming-guides/proto3/
- PostgreSQL privileges: https://www.postgresql.org/docs/current/ddl-priv.html
- Mermaid syntax: https://mermaid.js.org/
- Terraform plugin architecture: https://developer.hashicorp.com/terraform/plugin/how-terraform-works
- Caddy extension architecture: https://caddyserver.com/docs/extending-caddy
- Drupal development: https://www.drupal.org/docs/develop
- WordPress plugins and themes: https://developer.wordpress.org/plugins/ and https://developer.wordpress.org/themes/
- NetBox plugin development: https://netbox.readthedocs.io/en/stable/plugins/development/
- OWASP Application Security Verification Standard: https://owasp.org/www-project-application-security-verification-standard/
- OWASP Authentication and Session Management Cheat Sheets: https://cheatsheetseries.owasp.org/
- WCAG: https://www.w3.org/WAI/standards-guidelines/wcag/

They are references for implementation decisions, not requirements to reproduce those products. Validate supported versions and licenses. State default technology choices as recommendations unless fixed by the actual project. Record unresolved topics and high-impact trade-offs in ADRs; do not claim a contract, tool, feature or deployment exists before it is implemented.

Additional implementation references for the v5.0 operational requirements (consult the current selected versions; this list is not a claim of fresh external research or certification):
- Go diagnostics and runtime: https://go.dev/doc/diagnostics and https://pkg.go.dev/runtime/debug
- PostgreSQL monitoring and backup: https://www.postgresql.org/docs/current/monitoring.html and https://www.postgresql.org/docs/current/backup.html
- systemd execution and resource controls: https://www.freedesktop.org/software/systemd/man/latest/systemd.exec.html and https://www.freedesktop.org/software/systemd/man/latest/systemd.resource-control.html
- SLSA: https://slsa.dev/
- SPDX and CycloneDX: https://spdx.dev/ and https://cyclonedx.org/
- OWASP secure development and verification: https://owasp.org/www-project-application-security-verification-standard/

## Reference Research — Source-to-Decision Map

The following primary references were recorded as reviewed on 2026-12-19 in the v4.0 blueprint. The v5.0 operational additions are architectural recommendations; their implementation references are listed separately above and must be validated for the selected versions. They are selected for relevance, not ranked as universally best. The design above is an adaptation for a small-to-growing Go platform. Do not import every pattern, technology or organizational practice from these systems.

| Primary source | Adopted principle | Deliberate limit |
|---|---|---|
| [arc42](https://arc42.org/) and [building block view](https://docs.arc42.org/section-5/) | Complete architecture coverage, ownership, quality and risks | Lean documentation proportional to project |
| [arc42 decisions](https://docs.arc42.org/section-9/) | Record important decisions and rationale | No ADR for trivial changes |
| [C4 model](https://c4model.com/) | Context, container, component and supporting runtime/deployment views | Not a mandatory diagram syntax or service topology |
| [Backstage architecture](https://backstage.io/docs/overview/architecture-overview/) | Shared platform services, frontend/backend extension contributions | No adoption of its TypeScript stack or package taxonomy |
| [Terraform plugin architecture](https://developer.hashicorp.com/terraform/plugin/how-terraform-works) | Separate executable plugins and RPC contract | No Terraform provider model or infrastructure semantics |
| [Microsoft API design](https://learn.microsoft.com/en-gb/azure/architecture/microservices/design/api-design) | Resource contracts, versioning, idempotency | No mandatory microservices |
| [Microsoft anti-corruption layer](https://learn.microsoft.com/azure/architecture/patterns/anti-corruption-layer) | Translate external semantics at adapter boundary | No extra service for every adapter |
| [Microsoft transient fault handling](https://learn.microsoft.com/azure/architecture/best-practices/transient-faults) | Bounded retries and failure handling | No retries of unsafe mutations |
| [GitLab API style guide](https://docs.gitlab.com/development/api_styleguide/) | Consistent API representation and shared service implementation | No mandatory GraphQL or Rails conventions |
| [OpenAPI](https://spec.openapis.org/oas/) and [RFC 9457](https://www.rfc-editor.org/rfc/rfc9457.html) | Machine-readable HTTP contracts and standardized problem details | Pin a supported specification version |
| [Google engineering practices](https://google.github.io/eng-practices/review/) | Review design, behavior, complexity and tests | No assumption of Google's team size or tooling |
| [Google SRE SLOs](https://sre.google/workbook/implementing-slos/) | User-relevant reliability measurement and targets | No fabricated SLO or availability guarantee |
| [OpenTelemetry signals](https://opentelemetry.io/docs/concepts/signals/) | Correlated telemetry where useful | No mandatory telemetry cluster |
| [OWASP ASVS](https://asvs.owasp.org/) | Versioned testable application security requirements | Risk-based applicability; no certification claim |
| [NIST SSDF](https://csrc.nist.gov/Projects/ssdf) | Secure development, release and vulnerability response | Proportionate process, not a compliance claim |

When using this recipe, verify the current versions and compatibility of actual selected dependencies, standards and tools. Add source links to material ADRs. Distinguish source facts, design recommendations, project requirements and verified implementation evidence.

## Final Rule

The platform has four primary ownership areas:

CORE
ADMIN
MODULES
THEMES

Describe them through Backend, Frontend, API, Integration, Data, Security and Operations views. These views do not create additional installable package types or mandatory services.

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

Keep operations understandable. Standalone is the reference deployment; scale vertically and measure first. Scale out only after a justified and verified design.

Allow the platform to grow through Modules and Themes without turning Core into the application itself.

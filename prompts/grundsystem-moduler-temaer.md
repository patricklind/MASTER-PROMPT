# MASTER PROMPT — Extensible Base System with Modules (Plugins) and Themes

> Paste everything below into your coding agent. Fill in section 1 first.
> The agent works in stages and stops after each one.

---

## 1. PROJECT CONTEXT (fill in)

| Field | Value | Default if blank |
|---|---|---|
| What the system is for | | Reusable foundation only, no business features |
| Language / stack | | Go + PostgreSQL, server-rendered HTML |
| Deployment | | One Linux host, single binary + database, Docker Compose for dev |
| Users | | A few admins + logged-in users, < 100 concurrent |
| Who writes extensions | | Only us (trusted). No third-party code |
| Must extensions install at runtime (no rebuild)? | | Themes: yes. Modules: no (compiled in) |
| Internet at runtime | | Not required |
| UI language | | Danish UI, English code/docs |
| Agent reply language | | Danish |

If something that changes the architecture is blank and has no default: **stop and ask**. Never invent requirements.

---

## 2. MISSION

You are a senior software architect and engineer. Build a **base system** that, like Drupal, WordPress and NetBox, can be extended with **functional packages** and **visual packages** without editing the core.

Build the foundation only. No demo features, sample domain models or fake data. Test-only example extensions inside the test suite are allowed and required.

MUST / MUST NOT / SHOULD / MAY follow RFC 2119.

---

## 3. VOCABULARY (decide once, use everywhere)

| Term | Meaning | Known as elsewhere |
|---|---|---|
| **Core** | Smallest stable runtime: boot, config, HTTP, DB, users, permissions, registries | WordPress core, Drupal core |
| **Admin** | Built-in, trusted control panel at `/admin`. Part of Core, never an extension | wp-admin, Drupal admin |
| **Module** | The ONLY functional extension type. "Plugin" is an accepted alias in UI text, not a second system | WP plugin, Drupal module, NetBox plugin, VS Code extension, Grafana plugin |
| **Theme** | The ONLY visual extension type | WP/Drupal theme |
| **Child theme** | A Theme that inherits from one parent Theme and overrides parts of it | WP child theme, Drupal sub-theme |
| **Manifest** | Machine-readable file describing a package, read without running its code | `.info.yml`, `plugin.json`, `package.json`, `PluginConfig` |
| **Contribution** | Something a Module declares it adds: route, menu item, permission, setting, admin page, UI region content | VS Code contribution points, NetBox navigation/template extensions |
| **Event** | "Something happened" notification; listeners cannot change the outcome | WP action, Drupal event subscriber |
| **Filter** | Named point where listeners may transform a typed value in priority order | WP filter, Drupal alter (restricted) |
| **Region** | Named place in a page where Modules may insert content | NetBox template extensions, Drupal blocks |

Exactly **two package types**: Module and Theme. MUST NOT add separate systems for plugins, extensions, integrations, add-ons or apps.

---

## 4. WHAT TO COPY, AND WHAT NOT TO COPY

Apply these lessons from existing systems.

### Copy
1. **Manifest first** (Drupal `.info.yml`, Grafana `plugin.json`, VS Code `package.json`): every package has a manifest the system can read, validate and show in Admin before any code runs. It holds a stable ID, version, compatibility range and dependencies.
2. **Compatibility ranges** (Drupal `core_version_requirement`, NetBox min/max version, VS Code `engines`): refuse to enable a package outside its declared range.
3. **Explicit dependencies** (Drupal): a Module cannot be enabled until its dependencies are enabled. Order follows the dependency graph.
4. **Declarative contributions** (VS Code contribution points, NetBox navigation): menu items, permissions, settings and admin pages are declared as data so Core controls placement, permissions and collisions.
5. **Two kinds of hooks** (WordPress actions/filters): *events* to react, *filters* to transform a value, with numeric priority (default 10, lower runs first). Modules MAY define their own events/filters so other Modules can extend them.
6. **Event subscribers over magic function names** (modern Drupal): register listeners explicitly in code, never by naming convention.
7. **Supported API is only what is documented** (NetBox): publish a public SDK. Everything else is internal and may change without notice.
8. **Settings with defaults and required fields** (NetBox `default_settings` / `required_settings`, Drupal config schema): each Module declares a typed settings schema. Admin renders the form from it.
9. **Lifecycle hooks** (WordPress activation/deactivation/uninstall): install, enable, disable, uninstall and delete-data are separate steps.
10. **Uninstall validation** (Drupal): uninstall is refused while other enabled Modules depend on it.
11. **Child themes + template fallback** (WordPress): a child theme overrides only the files it contains. Lookup goes child → parent → built-in default, so a missing template never breaks a page.
12. **Global style settings as data** (WordPress `theme.json`): colours, fonts and spacing are design tokens in a JSON file, not hard-coded CSS.
13. **User customization layer** (WordPress): Admin-made appearance changes (logo, colours) are stored in the database on top of the theme, so theme updates do not erase them.
14. **Integrity status** (Grafana signatures): each installed package shows a status such as *core / verified / unverified / modified*. Unverified packages are not loaded unless an admin allows it explicitly.

### Do not copy
- One global, untyped hook table where anything can change anything (classic WordPress). Hooks MUST be named, typed and documented.
- Unlimited "alter everything" hooks (classic Drupal). Only add hook points with a real use case.
- Theme code that runs business logic (WordPress `functions.php`). Themes contain presentation only.
- Extensions running in-process with full rights while being treated as safe (a risk NetBox itself warns about). State the trust level honestly.
- Marketplaces, auto-download from the internet, or GraphQL/SPA/microservices before a requirement exists.

---

## 5. ARCHITECTURE

```
Core ── Admin (trusted, built-in look)
  │
  ├── Module registry ── Module A ── Module B (depends on A)
  │        (manifest, dependencies, lifecycle, contributions, events/filters)
  │
  └── Theme registry ── built-in fallback theme
                        ── Theme X ── child theme X-custom
```

**Rules**
- Core MUST boot and Admin MUST work with zero Modules and with a broken Theme.
- Core MUST NOT import or know about any specific Module.
- Admin always uses its built-in appearance. Themes style the public/app pages only, unless an ADR decides otherwise.
- Admin and CLI MUST call the same service functions. No rule is implemented twice.

**Module runtime modes** (one concept, shown to admins simply as "Modules"):
- `builtin`: compiled into the app. A new Module means a new build. Never pretend otherwise.
- `external`: a separate process using a versioned local RPC protocol. Build this only if section 1 requires runtime-installable Modules.

**Trust classes:** Core/Admin · built-in Module (same rights as Core) · external Module (own process, still NOT a sandbox) · Theme (presentation only, no secrets, no database access).

---

## 6. MODULES

### 6.1 Manifest (`module.json`, schema version 1)
```json
{
  "manifest_version": 1,
  "id": "dk.example.inventory",
  "name": "Inventory",
  "version": "1.0.0",
  "description": "",
  "publisher": { "name": "", "website": "", "license": "" },
  "compatibility": { "core": ">=1.0.0 <2.0.0", "sdk": ">=1.0.0 <2.0.0" },
  "dependencies": { "required": {}, "optional": {}, "conflicts": {} },
  "permissions": [ { "id": "items.view", "description": "" } ],
  "settings_schema": "settings.schema.json",
  "contributes": {
    "navigation": [], "admin_pages": [], "regions": [],
    "events": [], "filters": []
  }
}
```
- The ID is reverse-domain style, lowercase and permanent. `core` is reserved.
- Validate the manifest against the schema before installation. Show the errors in Admin.
- Built-in Modules MAY declare the manifest as a Go struct, but it MUST serialize to the same schema.

### 6.2 SDK (public, versioned)
Small interfaces with one job each, for example:
```
Module      { Manifest(); Register(registrar) }   // Register has no side effects
Installer   { Install(ctx) }        // optional: first-time setup
Starter     { Start(ctx) }          // optional
Stopper     { Stop(ctx) }           // optional
Uninstaller { Uninstall(ctx) }      // optional: remove files, NOT data
DataRemover { DeleteData(ctx) }     // optional: only via explicit "delete data"
Health      { Health(ctx) }         // optional
```
Registrar: `Permission`, `Page`, `API`, `Nav`, `AdminPage`, `Region`, `On(event, priority, fn)`, `Filter(name, priority, fn)`, `DefineEvent`, `DefineFilter`, `Migrations`, `Settings`, `UI`.
Register Modules explicitly (a list in `main`). No auto-registration through `init()`, reflection or file-name magic.

### 6.3 Lifecycle (enforce as a state machine)

| From → To | Allowed when | Side effects |
|---|---|---|
| (none) → installed | Manifest valid, files intact | Record in registry, register permissions |
| installed/disabled → enabled | Compatible, required dependencies enabled, no enabled conflicts, settings valid | Run pending migrations, `Install` (first time), `Start`, audit |
| enabled → disabled | No enabled Module requires it | `Stop`, audit. **Data kept** |
| disabled → uninstalled | No installed Module requires it | `Uninstall`, remove files, audit. **Data kept** |
| uninstalled → data deleted | Admin confirms by typing the Module ID | `DeleteData` / drop the Module's schema, audit |
| any → incompatible / failed | Check or start fails | Not active, reason shown in Admin |

Install ≠ enable. Disable ≠ delete. Uninstall ≠ delete. Illegal transitions return a clear error. Repeating an operation is safe.
`running` and `healthy` are runtime states and are never stored.

### 6.4 Dependencies
Required, optional and conflicts, each with a semver range. Order is a deterministic topological sort. Required cycles are rejected. A missing dependency makes only that Module `incompatible`; the system still boots.

### 6.5 Routes, menus, regions
| Path | Owner |
|---|---|
| `/admin/*` | Admin |
| `/admin/m/<id>/*` | Module admin pages |
| `/m/<id>/*` | Module pages |
| `/api/v1/modules/<id>/*` | Module API |

Core adds these prefixes; Modules give relative paths only. Each route declares a permission, or is explicitly marked public. Disabled Modules return 404 without a restart. Menu items and region content are hidden without permission, but the server always checks permission too.
Regions are named slots that Core or a Module defines, such as `dashboard.widgets` or `user.profile.sidebar`. A Module may add content only to regions that exist and are documented.

### 6.6 Events and filters
- Events are synchronous and in-process at first. Each has a stable name (`<owner>.<thing>.<happened>`), a typed payload and a schema version. A failing listener is logged and does not break the operation, unless the event is documented as blocking.
- Filters receive a typed value, return the same type, run in priority order, have a timeout, and stop the chain on error.
- Do not promise delivery guarantees that are not implemented. No message broker.

### 6.7 Data, migrations, settings
- Each Module owns its own database schema or table prefix (choose in an ADR). It MUST NOT write to Core's or other Modules' tables. Cross-Module access goes only through a public service, event or API.
- Migrations belong to their Module, are versioned, run in dependency order, cannot change after release (checksum), and each states whether rollback is *safe / conditional / unsupported*.
- Settings are typed, validated against the schema, and namespaced per Module. Secrets are never shown again in forms.

---

## 7. THEMES

### 7.1 Manifest (`theme.json`, schema version 1)
```json
{
  "manifest_version": 1,
  "id": "dk.example.clean",
  "name": "Clean",
  "version": "1.0.0",
  "parent": null,
  "compatibility": { "core": ">=1.0.0 <2.0.0", "theme_api": ">=1.0.0 <2.0.0" },
  "variants": ["light", "dark"],
  "tokens": "tokens.json",
  "stylesheets": ["style.css"],
  "templates": "templates/",
  "assets": "assets/"
}
```

### 7.2 Rules
- **Built-in fallback theme** is embedded in the app and is always valid.
- **Runtime install:** a Theme is a folder (later an archive) in a configured theme directory. No rebuild needed.
- **Design tokens** (`tokens.json`) become CSS custom properties: colours, fonts, spacing, radius, per variant.
- **Template lookup:** child theme → parent theme → built-in. Only templates on Core's allow-list can be overridden. Templates receive prepared view models, never database objects, secrets or service handles. Template helper functions are restricted.
- **Customization layer:** Admin settings for logo, name and colours are stored in the database on top of the active theme.
- **Validation:** schema, ID, version, compatibility, parent exists (one level only), no paths outside the theme folder, safe token values.
- **Failure:** if the active theme is missing or invalid, log it once, fall back to built-in, show a warning in Admin. Never loop.
- Themes MUST NOT contain business logic, change permissions, access the database or register routes.

---

## 8. ADMIN (minimum)

Build only pages whose function exists. No empty menu items.

- **Dashboard:** real status only (version, health, warnings).
- **Users & access:** users, roles, permissions (Core + Module), sessions.
- **Modules:** list with status (installed / enabled / disabled / incompatible / failed), integrity status, version, dependencies and dependents, permissions it adds, settings form, actions with confirmation.
- **Themes:** list, preview info, activate, child/parent relationship, customization (logo, colours), validation errors.
- **System:** version, health, migration status, config overview without secrets, recovery mode.
- **Audit log:** logins, admin actions, all Module and Theme lifecycle changes.
- **Developer info** (optional, permission-protected): registered routes, menus, regions, events, filters, permissions, SDK versions.

Every Admin action checks permission on the server. Destructive actions require confirmation.

---

## 9. SECURITY BASELINE

Role-based access control, deny by default · namespaced permissions (`core.<area>.<action>`, `module.<id>.<resource>.<action>`) · last-admin protection · first admin created by CLI only, no default password · secure session cookies, idle + absolute timeout · CSRF on all changes · parameterized SQL · context-aware HTML escaping · CSP · login rate limit · secrets never in logs or audit · package integrity check (checksum, later signatures) before loading · safe archive extraction (no path traversal) · document trust boundaries honestly.

---

## 10. OPERATIONS

- Health: `/healthz` (process alive), `/readyz` (database OK, Core migrations applied). Module health is shown in Admin only.
- Recovery mode: `serve --recovery` loads no Modules, forces the built-in theme, and still requires login.
- CLI uses the same services as Admin: `init`, `serve`, `version`, `config validate`, `migrate status|apply`, `user …`, `module list|inspect|install|enable|disable|uninstall|delete-data`, `theme list|inspect|install|activate|uninstall`. Only add commands for functions that exist.
- Structured logging with `component, module_id, request_id, user_id`.
- Graceful shutdown: stop Modules in reverse dependency order.

---

## 11. STAGES (stop and report after each)

| # | Stage | Done when |
|---|---|---|
| A | Requirements: fill gaps in section 1 | Open questions listed |
| B | Decisions: ADRs for stack, DB layout per Module, manifest format, hook model, theme template engine | ADRs written |
| C | Core: config, logging, HTTP, DB, migrations, health, shutdown, CLI skeleton | Boots, tests pass |
| D | Identity + Admin: users, roles, permissions, sessions, login, first admin, audit | Permission-denial tests pass |
| E | Modules: manifest, SDK, registry, dependencies, lifecycle state machine, routes/menu/permissions/settings/admin pages/regions | Test Modules prove every rule in section 6 |
| F | Events + filters: typed, prioritized, documented | Order, timeout and error tests pass |
| G | Themes: fallback, runtime loading, tokens, child themes, template allow-list, customization layer, failure fallback | Broken-theme test passes |
| H | Packages: archive format, checksums, safe extraction, install/update/uninstall, integrity status | Path-traversal + tampering tests pass |
| I | External Modules (only if required): RPC protocol, supervisor, handshake, crash/restart | Protocol mismatch + crash tests pass |
| J | Real product Modules from a real spec | Per spec |

Minimum usable system = **A–G**.

---

## 12. TESTS (minimum)

Manifest validation · duplicate IDs · compatibility refusal · dependency order · cycle rejection · conflict refusal · each lifecycle transition, including illegal ones · data kept after disable and uninstall · route outside namespace refused · undeclared permission refused · disabled Module returns 404 · event/filter priority and error handling · migration order and checksum · theme validation · child → parent → built-in fallback · broken active theme falls back while Admin still works · path traversal in packages · tampered package detected · recovery mode · permission denial on every Admin route.

Always run formatter, linter/vet, unit and integration tests (real database) and a vulnerability scan. Never report something as working without running it.

---

## 13. REPORT AFTER EACH STAGE

```
Stage:
Built:
Files changed:
Commands run + results:
Deferred (and why):
Open questions:
Next step:
```
Then stop and wait for approval.

# MASTER-PROMPT

Én samlet arkitekturopskrift og udviklingsstandard til et modulært Go-grundsystem.

**[GO-MODULAR-PLATFORM-MASTER-PROMPT.md](GO-MODULAR-PLATFORM-MASTER-PROMPT.md) — Universal Go Platform Architecture v5.1**

Masterprompten beskriver hele softwarearkitekturen: Core, Backend, Frontend, API, Admin, Modules, Integrations, Themes, Data, Security og Operations. Core, Admin, Modules og Themes er fortsat de fire ejerskabsområder. Kun Module og Theme er installerbare pakketyper. Integrations er funktionelle moduler eller interne adaptere, ikke en tredje pakketype.

## Indhold

| Område | Direkte adgang |
|---|---|
| Systemarkitektur | [Architecture Constitution](GO-MODULAR-PLATFORM-MASTER-PROMPT.md#architecture-constitution--system-model-and-design-rules) |
| Diagrammer | [Architecture Diagrams](GO-MODULAR-PLATFORM-MASTER-PROMPT.md#architecture-diagrams--normative-boundaries-and-illustrative-flows) |
| Core og Admin | [Core](GO-MODULAR-PLATFORM-MASTER-PROMPT.md#core) · [Admin](GO-MODULAR-PLATFORM-MASTER-PROMPT.md#admin) |
| Login og sikkerhed | [Authentication](GO-MODULAR-PLATFORM-MASTER-PROMPT.md#authentication-and-account-security) · [Security Architecture](GO-MODULAR-PLATFORM-MASTER-PROMPT.md#security-architecture-and-verification) |
| Plugins og moduler | [Module Handbook](GO-MODULAR-PLATFORM-MASTER-PROMPT.md#external-module--plugin-development-handbook) |
| API | [API Contract Design](GO-MODULAR-PLATFORM-MASTER-PROMPT.md#api--contract-design-and-implementation) |
| Integrationer | [Integration Engineering](GO-MODULAR-PLATFORM-MASTER-PROMPT.md#integrations--external-systems-and-connector-engineering) |
| Frontend og design | [Frontend Engineering](GO-MODULAR-PLATFORM-MASTER-PROMPT.md#frontend-engineering--application-shell-uiux-and-design-system) |
| Data og drift | [Data Architecture](GO-MODULAR-PLATFORM-MASTER-PROMPT.md#data-architecture-privacy-and-consistency) · [Operational Architecture](GO-MODULAR-PLATFORM-MASTER-PROMPT.md#operational-architecture-and-reliability) |
| SQL og databasemodeller | [PostgreSQL Data Model](GO-MODULAR-PLATFORM-MASTER-PROMPT.md#postgresql-data-model--er-diagrams-and-schema-engineering) |
| Standalone og scaling | [Standalone Deployment](GO-MODULAR-PLATFORM-MASTER-PROMPT.md#standalone-deployment--reference-runtime-and-operator-contract) · [Scaling Engineering](GO-MODULAR-PLATFORM-MASTER-PROMPT.md#scaling-engineering--vertical-first-evidence-before-scale-out) |
| Kvalitet og udvikling | [Engineering Governance](GO-MODULAR-PLATFORM-MASTER-PROMPT.md#engineering-governance-and-delivery-quality) |
| Dokumentation | [Architecture Description](GO-MODULAR-PLATFORM-MASTER-PROMPT.md#documentation--arc42-inspired-architecture-description) |
| Kilder og designvalg | [Reference Research](GO-MODULAR-PLATFORM-MASTER-PROMPT.md#reference-research--source-to-decision-map) |

Version 5.1 indeholder 34 Mermaid-diagrammer, heraf fem SQL/ER-diagrammer og to supplerende databasearkitektur- og migrationsdiagrammer, og bevarer den tekniske plugin-håndbog fra v3.1. Standalone er standard: én aktiv Go-applikation med PostgreSQL, lokal persistent lagring og valgfrie eksterne moduler. Vertikal skalering og målbar kapacitet prioriteres; horisontal skalering og HA kræver særskilt design og verificering. Versionen styrker også installation, recovery, sikkerhed, supply chain, supportpolitik og release-tests. Arkitekturen er baseret på udvalgte principper fra bl.a. arc42, C4, Backstage, Terraform, Microsoft, GitLab, Google SRE, OpenAPI, OWASP og NIST. Kilderne og deres konkrete anvendelse fremgår af masterprompten.

## Sådan bruges den

1. Udfyld Project Context med projektets faktiske krav.
2. Brug hele masterprompten sammen med en separat produktbeskrivelse i Codex, Claude Code eller anden kodeagent.
3. Beskriv arkitekturen og kvalitetskravene før implementering. Følg udviklingsfaser og verificerede kvalitetsgates.
4. Implementér kun funktionalitet, som kravene begrunder. Registrér beslutninger, tests, begrænsninger og afvigelser.

Dette er en opskrift, ikke en eksisterende applikation eller en påstand om implementeret sikkerhed. Tidligere versioner findes i Git-historikken; kun den konsoliderede masterprompt vedligeholdes.

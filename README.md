# MASTER-PROMPT

Én samlet arkitekturopskrift til et modulært Go-grundsystem.

## Masterprompt

**[GO-MODULAR-PLATFORM-MASTER-PROMPT.md](GO-MODULAR-PLATFORM-MASTER-PROMPT.md) — Universal Go Platform Architecture, v3.1**

Den konsoliderede masterprompt erstatter tidligere versioner og omfatter Core, Admin, Modules og Themes, herunder:

- Login, brugere, grupper, roller, rettigheder, MFA, SSO og sessions.
- Module SDK, indbyggede og eksterne moduler, afhængigheder og livscyklus.
- 14 Mermaid-diagrammer for arkitektur, data, sikkerhed, installation, drift og udvikling.
- [Teknisk udviklingshåndbog for eksterne moduler/plugins](GO-MODULAR-PLATFORM-MASTER-PROMPT.md#external-module--plugin-development-handbook): Go SDK, gRPC, manifest, processtyring, UI, rettigheder, database, pakker og tests.
- Themes, child themes, UI-regioner, hooks og events.
- Pakkehåndtering, opdateringer, dataejerskab, sikkerhed, backup og recovery.
- Git, CI/CD, test, deployment og en kontrolleret udviklingsrækkefølge.

## Sådan bruges den

1. Åbn masterprompten, og udfyld Project Context med projektets faktiske krav.
2. Kopiér den fulde prompt til din kodeagent (Codex, Claude Code m.fl.) sammen med en separat produktbeskrivelse.
3. Følg udviklingsfaserne og de tilhørende tests og godkendelser. Implementér kun den funktionalitet, som kravene begrunder.

Der er præcis fire hoveddele og to installerbare pakketyper: Module og Theme. Grundsystemets opskrift er ikke en eksisterende applikation.

Tidligere promptfiler findes fortsat i Git-historikken; kun den konsoliderede version vedligeholdes fremover.

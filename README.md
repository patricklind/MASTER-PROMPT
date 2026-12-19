# MASTER-PROMPT

Prompts til kodeagenter (Codex, Claude Code m.fl.) til at bygge et udvideligt grundsystem med moduler og temaer.

| Fil | Hvad | Brug når |
|---|---|---|
| [`prompts/grundsystem-moduler-temaer.md`](prompts/grundsystem-moduler-temaer.md) | Generel prompt inspireret af Drupal, WordPress, NetBox, VS Code og Grafana. Stack vælges i skemaet (standard: Go + PostgreSQL). | Du vil have moduler (plugins), temaer, child themes, hooks/events og regioner |
| [`prompts/go-grundsystem-v2.md`](prompts/go-grundsystem-v2.md) | Strammere Go-specifik version med faste tekniske valg (net/http, pgx, html/template). | Du har allerede besluttet dig for Go |
| [`GO-MODULAR-PLATFORM-MASTER-PROMPT.md`](GO-MODULAR-PLATFORM-MASTER-PROMPT.md) | Komplet, selvstændig Go-arkitekturopskrift v2.0 med udvidet login, identitets- og brugerstyring, module SDK, themes, sikkerhed, pakkehåndtering, backup og Git/CI/CD. | Du ønsker den fulde blueprint til et nyt projekt |

## Sådan bruges en prompt

1. Åbn filen og udfyld skemaet i sektion 1 (tomme felter får en standardværdi).
2. Kopiér alt under linjen `---` ind i din kodeagent i et tomt repo.
3. Agenten arbejder i faser og stopper efter hver fase med en rapport. Godkend, før den går videre.

Den komplette Go-masterprompt kan kopieres i sin helhed og kombineres med en særskilt produktbeskrivelse og projektspecifikke udviklingsregler. Den er en opskrift, ikke en færdig applikation.

## Fælles arkitekturprincipper

- Fire dele: Core, Admin, Modules, Themes.
- To pakketyper: Module (alias plugin) og Theme. Ingen parallelle plugin-/extension-systemer.
- Core skal kunne starte uden moduler, og Admin skal virke selv med et ødelagt tema.
- Deaktiver ≠ afinstallér ≠ slet data.
- Agenten må ikke opfinde forretningsfunktioner eller påstå noget virker uden at have kørt det.

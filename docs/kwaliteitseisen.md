# Kwaliteitseisen

Eisen aan de specificatie en het beheer ervan.

| # | Eis | Toets |
|---|---|---|
| K1 | De spec is een geldig OpenAPI 3.0-document zonder fouten. | CI: `oas3-validatie` |
| K2 | De spec voldoet aan de NL API Design Rules (versie in `mise.toml`) zonder fouten of waarschuwingen. | CI: `api-design-rules` |
| K3 | Foutresponses zijn `application/problem+json` met een stabiele `code`. | Review |
| K4 | Voorbeelden bevatten geen echte persoonsgegevens (alleen `example.nl` en testwaarden). Een BSN staat nooit in een pad of querystring. | Review |
| K5 | Wijzigingen verlopen via een PR. Een architectuurbesluit krijgt een ADR in `docs/adr/`. | Review |
| K6 | `info.version` volgt semantische versionering. Zolang er geen client is aangesloten geldt `0.x`. | Review |
| K7 | Begrippen in de spec komen uit `GLOSSARY.md`. | Review |
| K8 | De tenant volgt uit het OIN in het token, nooit uit de request-body. | Review |

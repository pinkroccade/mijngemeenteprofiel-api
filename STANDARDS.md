# Standaarden-toetsing: Mijn Gemeenteprofiel API

Dit document legt vast tegen welke standaarden `mijngemeenteprofiel-openapi.yaml` is getoetst, en hoe.
De structuur volgt de TOGAF Standards Information Base (SIB), aangevuld met `Datum getoetst` en
`Rationale` voor traceerbaarheid.

| Standaard | Versie | Status | Conformiteitstoets | Datum getoetst | Rationale |
|---|---|---|---|---|---|
| OpenAPI Specification | 3.0.3 | Verplicht | Automatisch, CI: `.github/workflows/oas3-validatie.yml` (`mise run validate-oas-spec`, Redocly CLI `lint`) | Elke CI-run | Machineleesbaar contract. |
| NL API Design Rules (Logius) | `ADR_VERSION` in [`mise.toml`](mise.toml) | Verplicht voor overheids-API's | Automatisch, CI: `.github/workflows/api-design-rules.yml` (`mise run validate-nl-api-design-rules`, DON Checker, faalt op waarschuwingen) | Elke CI-run | Aansluiting bij de Nederlandse API-strategie. |
| RFC 9457: Problem Details for HTTP APIs | n.v.t. | Verplicht | Handmatige review; `Probleem`-schema met stabiele `code` | Nog niet getoetst | Eenduidig foutformaat. |
| Wet modernisering elektronisch bestuurlijk verkeer (WMEBV), wijziging van afdeling 2.3 Awb ([Stb. 2023, 183](https://zoek.officielebekendmakingen.nl/stb-2023-183.html)) | Wet van 10 mei 2023; inwerkingtreding bij koninklijk besluit (niet gecontroleerd of er al een KB is) | Drijver | Nog niet getoetst; geen artikelmapping gemaakt | Nog niet getoetst | Een bestuursorgaan mag alleen elektronisch berichten als de ontvanger uitdrukkelijk kenbaar heeft gemaakt daarlangs bereikbaar te zijn (art. 2:8 Awb). De API laat de inwoner dit vastleggen. Uitvoering: [handreiking Digitale Overheid](https://www.digitaleoverheid.nl/wp-content/uploads/sites/8/2024/12/handreiking-implementatie-wet-modernisering-elektronisch-bestuurlijk-verkeer-awb-2023-v3.pdf), [VNG](https://vng.nl/wmebv). Geen juridisch oordeel. |
| NL GOV Assurance profile for OAuth 2.0 | v1.1.0 | Voorgenomen | Nog niet getoetst (issue #7) | Nog niet getoetst | Beveiliging met client credentials (`private_key_jwt`). |
| E.164 (telefoonnummers) | n.v.t. | Voorgenomen | Nog niet getoetst (issue #2) | Nog niet getoetst | Eenduidige, internationaal geldige opslag van telefoonnummers. |
| RFC 5322 addr-spec (e-mailadressen) | n.v.t. | Voorgenomen | Nog niet getoetst (issue #2) | Nog niet getoetst | Eenduidige opslag van e-mailadressen, zonder weergavenaam. |
| BCP 47 (taaltags) | n.v.t. | Voorgenomen | Nog niet getoetst (issue #4) | Nog niet getoetst | Eenduidige taalvoorkeur. |

## Toelichting

- **Automatisch**: afgedwongen in de CI-pipeline (GitHub Actions).
- **Handmatig**: beoordeeld tijdens het ontwerptraject en vastgelegd in dit document of in `docs/adr/`.
- Alle tool- en standaardversies staan vastgepind in [`mise.toml`](mise.toml); lokaal en in CI worden dezelfde versies en taken gebruikt.

## Open punten

- Voor de aanspreektitel en voornaamwoorden is geen Nederlandse overheidsstandaard gevonden. Het zijn gesloten lijsten die we zelf definiëren (issue #4).

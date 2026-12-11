# Bijdragen

| Wat | Hoe |
|---|---|
| Vraag, opmerking of bezwaar | Open een issue en noem het veld of het begrip uit [`GLOSSARY.md`](GLOSSARY.md). |
| Concrete wijziging | Pull request op `mijngemeenteprofiel-openapi.yaml`. |
| Open vraagstuk | Issue met label `needs-info`. Zie [`docs/agents/triage-labels.md`](docs/agents/triage-labels.md). |

Het OpenAPI-schema is de bron van waarheid. Een architectuurbesluit krijgt een ADR in [`docs/adr/`](docs/adr/).
Eisen aan de spec: [`docs/kwaliteitseisen.md`](docs/kwaliteitseisen.md).

## Lokaal controleren

```shell
mise run validate-all
```

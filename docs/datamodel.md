# Datamodel

> **Referentie, niet bindend.** Dit conceptuele datamodel is een handreiking voor implementatoren en geen onderdeel van het API-contract. Het contract is de OpenAPI-spec. Hoe een implementatie gegevens opslaat en per tenant scheidt, is aan de implementatie.

Concept, ter review. Het BSN wordt alleen als HMAC bewaard (zie ADR 0001).

```mermaid
erDiagram
  PROFIEL ||--o{ CONTACTGEGEVEN : heeft
  PROFIEL ||--o| CONTACTGEGEVEN : "voorkeurskanaal"
  PROFIEL ||--o{ BEKEND_CONTACTGEGEVEN : "bekend bij gemeente"
  PROFIEL ||--o{ VERIFICATIEVERZOEK : "lopende verificatie"
  PROFIEL ||--o{ AUDITLOG : "vastgelegd in"

  PROFIEL {
    uuid id PK
    string bsnHmac UK
    int sleutelVersie
    string taal "BCP 47"
    string aanspreektitel "gesloten lijst"
    string voornaamwoorden "gesloten lijst"
    uuid voorkeurskanaalId FK
    timestamp aangemaaktOp
    timestamp gewijzigdOp
  }
  CONTACTGEGEVEN {
    uuid id PK
    uuid profielId FK
    string type "email | telefoon"
    string waarde "RFC 5322 addr-spec | E.164"
    timestamp geverifieerdOp
    string verificatiemethode "otp-email | otp-sms | wallet"
    date einddatum "optioneel"
  }
  BEKEND_CONTACTGEGEVEN {
    uuid id PK
    uuid profielId FK
    string type
    string waarde
    string registratiebron
    string instructie
    string aangeleverdDoor "client"
    timestamp aangeleverdOp
  }
  VERIFICATIEVERZOEK {
    uuid id PK
    uuid profielId FK
    string type
    string waarde
    string codeHash
    string verificatiemethode
    timestamp verlooptOp
    int pogingen
  }
  AUDITLOG {
    uuid id PK
    timestamp tijdstip
    string actor "client of inwoner"
    string actie
    uuid profielId
    string doel "bij TSA-lookup"
  }
  TENANT_INSTELLING {
    string type PK
    int herbevestigingsTermijnMaanden
  }
```

## Afgeleid, niet opgeslagen

- **Status van een contactgegeven**: `actueel` of `herbevestiging-nodig`, uit `geverifieerdOp` en de termijn in `TENANT_INSTELLING` voor dat type.
- **Voorkeurskanaal**: precies één per profiel, verwijst naar een `CONTACTGEGEVEN`.

## Keuzes ter review

- Een `CONTACTGEGEVEN` bestaat alleen na verificatie. Wachtende gegevens staan in `VERIFICATIEVERZOEK` (met `codeHash`, geen code), kortlevend en verwijderd na succes of verlopen.
- Verificeert de inwoner een waarde die ook als `BEKEND_CONTACTGEGEVEN` bestaat (zelfde type en waarde), dan verdwijnt het bekende gegeven.
- `AUDITLOG` bevat nooit contactwaarden of BSN.
- Tenant-gegevens (OIN, naam) staan los van de profielgegevens.

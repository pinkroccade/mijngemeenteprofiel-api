# BSN alleen als HMAC per tenant bewaren

Status: voorgesteld

> **Referentie-overweging, niet bindend.** Dit besluit beschrijft hoe een implementatie het BSN kan bewaren. Het is geen onderdeel van het API-contract. Bindend voor elke implementatie zijn de eisen in de spec, bijvoorbeeld dat een BSN nooit in een URL of querystring staat.

De service is niet de bron van het BSN: de mijnomgeving en de taakspecifieke applicaties hebben het al en sturen het mee. Wij bewaren het BSN daarom niet, ook niet versleuteld, maar alleen een HMAC erover. Dat is dataminimalisatie en privacy by design, en een databaselek geeft geen BSN's prijs.

- De HMAC-sleutel is per tenant (OIN), afgeleid uit één master-sleutel per omgeving (HKDF over het OIN) en staat buiten de database (KMS/HSM). Dezelfde persoon heeft per tenant een andere HMAC, zodat profielen niet tussen gemeenten te koppelen zijn.
- Een gewone hash is onvoldoende: er zijn maar ~10⁸ geldige BSN's, dus die is te brute-forcen.
- Naast elke HMAC staat een `sleutelversie`. Rotatie gebeurt lazy: bij het eerstvolgende gebruik, als de aanroeper het BSN meestuurt, wordt opnieuw gehasht met de nieuwe versie.
- Consumers hashen nooit zelf. Ze sturen het BSN in een POST-body over TLS (nooit in URL of querystring) en de service rekent. Dat houdt sleutelmateriaal bij één partij. Er is geen "exporteer alle BSN's".
- Elk endpoint dat een BSN accepteert valideert de elfproef. Het BSN komt niet in logs of tracing.

## Consequences

- Verhuizen naar een andere omgeving vraagt de master-sleutel mee te nemen (KMS-export of gewrapte sleutel). Een databasedump alleen is onbruikbaar.
- Raakt de master-sleutel zonder back-up verloren, dan zijn profielen niet meer aan inwoners te koppelen. Back-up en herstel van de sleutel horen in het beheerprotocol van de implementerende service.
- De aanroeper moet het BSN altijd meesturen. Een ongesleutelde hash of ander pseudoniem als identificatie is bewust niet gekozen: een afgesproken hash zonder geheime sleutel is te brute-forcen, en een gedeelde sleutel vergroot het risico en bemoeilijkt rotatie. De identificatie in de API heeft wel een `identificatieType` (v1: alleen `BSN`), zodat een later pseudoniem geen breuk is.
- De wettelijke grondslag voor het verwerken van het BSN is niet geverifieerd. Voorleggen aan de FG/juridische zaken.

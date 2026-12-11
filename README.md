# Mijn Gemeenteprofiel API

Een open API-specificatie waarmee inwoners hun contactgegevens en contactvoorkeuren bij hun gemeente beheren, zodat de gemeente weet **hoe** en **of** zij de inwoner mag en kan bereiken.

> **Lab-project, concept (`0.1.0-concept`).** Dit is een experimenteel initiatief van PinkRoccade Local Government: er zijn geen garanties over stabiliteit, planning of ondersteuning, en alles kan nog wijzigen. De spec bevat nu het skelet (beveiliging, foutformaat, headers). De resources volgen via de [issues](https://github.com/pinkroccade/mijngemeenteprofiel-api/issues). Er is nog geen stabiele versie om tegen te bouwen.

Deze repository bevat de **API-specificatie en de functionele doelen**, geen implementatie. Meerdere partijen mogen de API implementeren. Wat telt is dat implementaties op basis van dezelfde spec interoperabel blijven.

## Waarom deze API

Gemeenten bewaren contactgegevens van inwoners op veel plekken: in elke taakspecifieke applicatie (TSA) een eigen kopie. Die gegevens zijn zelden geverifieerd, raken verouderd en zeggen niets over de voorkeur van de inwoner. Voor de gemeente is daardoor onduidelijk welk gegeven klopt en waarlangs zij de inwoner mag benaderen. De inwoner heeft geen overzicht en geen zeggenschap.

Deze API legt dat om:

- De **inwoner is eigenaar** van zijn profiel en beheert het zelf, via de mijnomgeving van de gemeente (na inloggen met DigiD).
- Een **contactgegeven** (e-mailadres of telefoonnummer) wordt pas bewaard nadat de inwoner de eigendom heeft **geverifieerd**: met een bevestigingscode of via een wallet-attestatie.
- De inwoner legt **contactvoorkeuren** vast: voorkeurskanaal, taal, aanspreektitel en voornaamwoorden.
- TSA's kunnen contactgegevens **opzoeken en controleren**, en gegevens die zij al hebben **aanleveren** als "bekend contactgegeven". Zo'n gegeven is alleen ter informatie en niet door de inwoner te wijzigen via de service. De inwoner ziet wel waar het staat en hoe hij het daar kan aanpassen.
- Elke gemeente is een eigen **tenant**, geïdentificeerd door het OIN, met volledig gescheiden gegevens en instellingen.

De begrippen staan in [`GLOSSARY.md`](GLOSSARY.md).

### Wat dit niet is

- Geen implementatie of product. Wie de API aanbiedt, bepaalt zelf architectuur, opslag en infrastructuur.
- Geen centraal landelijk register.
- Geen vervanging van de BRP.
- Geen berichten- of verzendservice. De API legt vast *hoe* en *of* een inwoner bereikt wil worden, niet het bereiken zelf.
- Geen autorisatiebeleid per TSA. Welke TSA wat mag raadplegen bepaalt de gemeente.

## Relatie met het Rijk en de wet

**Wet modernisering elektronisch bestuurlijk verkeer (WMEBV).** De wet wijzigt afdeling 2.3 van de Awb ([Stb. 2023, 183](https://zoek.officielebekendmakingen.nl/stb-2023-183.html)). Een bestuursorgaan mag een bericht alleen elektronisch sturen als de ontvanger uitdrukkelijk kenbaar heeft gemaakt daarlangs voldoende bereikbaar te zijn (art. 2:8 Awb). De inwoner moet dat dus ergens kunnen vastleggen, en de gemeente moet het kunnen terugvinden. Dat is de functionele behoefte waarop deze API aansluit. De inwerkingtreding gebeurt bij koninklijk besluit. Zie voor de uitvoering de [handreiking van Digitale Overheid](https://www.digitaleoverheid.nl/wp-content/uploads/sites/8/2024/12/handreiking-implementatie-wet-modernisering-elektronisch-bestuurlijk-verkeer-awb-2023-v3.pdf) en [VNG](https://vng.nl/wmebv). De status in [`STANDARDS.md`](STANDARDS.md) is "nog niet getoetst". De README is geen juridisch oordeel over conformiteit.

**Profielservice van het Rijk.** MijnOverheid Zakelijk (Ministerie van BZK) ontwikkelt de [Profielservice](https://mijnoverheidzakelijk.nl/onderwerpen/profielservice/) ([broncode](https://code.overheid.nl/MinBZK/moza-profielservice)): één plek voor contactgegevens en -voorkeuren van burgers en ondernemers, voor alle aangesloten overheidsorganisaties. Peildatum 2026-12-11: de Profielservice is in bèta/ontwikkeling en wij hebben het OpenAPI-contract en de technische documentatie niet beoordeeld. Er is geen vastgestelde standaard waar gemeenten nu tegen kunnen bouwen.

Dit initiatief is een **los initiatief zonder formele band** met de Profielservice. Het adresseert dezelfde behoefte binnen het gemeentelijke domein, zodat gemeenten en hun mijnomgeving op korte termijn een oplossing kunnen realiseren. Wij sluiten zoveel mogelijk aan bij bestaande standaarden, waaronder de NL API Design Rules, en **streven naar aansluiting** op de Profielservice zodra die beschikbaar is. Op termijn kan deze API een bouwsteen worden die daarop aansluit. Dat is een intentie en geen toezegging, en geen goedgekeurd of afgestemd plan met Logius of BZK.

## Gebruik van de spec

De specificatie is [`mijngemeenteprofiel-openapi.yaml`](mijngemeenteprofiel-openapi.yaml) (OpenAPI 3.0.3), ook als [leesbare documentatie](https://pinkroccade.github.io/mijngemeenteprofiel-api/) beschikbaar. **De spec is de norm.** Een implementatie is interoperabel als zij zich aan de spec houdt. Ontwerpkeuzes in de spec zijn bindend. Wat hieronder staat is dat niet.

Een **conformiteitstest** (testsuite) die een implementatie kan draaien, hoort bij de API en is **voorgenomen** (`conformance/` in deze repo, zonder datum). Tot die er is, is de spec zelf het toetsingskader.

Standaarden waartegen de spec wordt getoetst: [`STANDARDS.md`](STANDARDS.md). Eisen aan de spec: [`docs/kwaliteitseisen.md`](docs/kwaliteitseisen.md).

## Handreikingen voor implementatoren

Deze documenten zijn **referentie-overwegingen** en **niet bindend**. Een implementatie mag ervan afwijken zolang zij de spec volgt.

- [`docs/adr/0001-bsn-alleen-als-hmac-bewaren.md`](docs/adr/0001-bsn-alleen-als-hmac-bewaren.md): BSN's als HMAC bewaren in plaats van in leesbare vorm.
- [`docs/datamodel.md`](docs/datamodel.md): conceptueel datamodel ter review.

Wat de API zelf vastlegt, bijvoorbeeld dat het BSN nooit in een URL of querystring staat en dat de tenant uit het OIN in het token volgt, staat in de spec en [`docs/kwaliteitseisen.md`](docs/kwaliteitseisen.md).

## Bijdragen en beheer

Initiatiefnemer is PinkRoccade Local Government. Andere partijen (gemeenten, leveranciers, Rijk) zijn welkom met vragen, bezwaren en voorstellen. Zie [`CONTRIBUTING.md`](CONTRIBUTING.md).

- De spec volgt semantische versionering (`info.version`). Brekende wijzigingen komen alleen in een nieuwe major-versie met een nieuw pad (`/v2`).
- Releases zijn git-tags met een changelog.
- Wijzigingen lopen via een pull request, beoordeeld door de initiatiefnemer. De governance houden we licht en verzwaren we als meer partijen aanhaken.

## Licentie

[EUPL-1.2](LICENSE). © PinkRoccade Local Government.

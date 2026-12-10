# Mijn Gemeenteprofiel

Generieke multitenant service waarin inwoners hun contactgegevens en contactvoorkeuren bewaren, zodat de gemeente weet hoe zij de inwoner kan en mag bereiken.

## Language

**Inwoner**:
Een natuurlijk persoon die bij de gemeente bekend is en inlogt met DigiD. De inwoner is de eigenaar van zijn profiel.
_Avoid_: Burger, klant, gebruiker

**Gemeente**:
De organisatie die de service afneemt. Geïdentificeerd door het OIN. Zie **Tenant**.
_Avoid_: Organisatie, klant

**Tenant**:
Een gemeente zoals de service die kent: een eigen, volledig gescheiden omgeving met eigen gegevens en instellingen, geïdentificeerd door het OIN.
_Avoid_: Omgeving, klantomgeving

**Mijnomgeving**:
Het inwonerportaal van de gemeente waarin de inwoner zijn profiel inziet en beheert.
_Avoid_: Portaal, MijnGemeente

**Taakspecifieke applicatie (TSA)**:
Een applicatie van de gemeente voor een specifieke taak, die contactgegevens van inwoners raadpleegt, controleert of aanlevert.
_Avoid_: Fachapplicatie, vakapplicatie, afnemer

## Profiel

**Profiel**:
Alles wat de gemeente van één inwoner bewaart over hoe deze bereikt wil worden.
_Avoid_: Partij, klantrecord

**Contactgegeven**:
Een telefoonnummer of e-mailadres van de inwoner waarop de gemeente hem kan bereiken. Een profiel kan meerdere contactgegevens hebben.
_Avoid_: Contactpunt, adres

**Contactvoorkeur**:
Een keuze van de inwoner over hoe de gemeente hem benadert, zoals het voorkeurskanaal, de taal en de aanspreektitel.
_Avoid_: Instelling

**Voorkeurskanaal**:
Het contactgegeven waarlangs de inwoner bij voorkeur benaderd wil worden. Er is er precies één per profiel.
_Avoid_: Primair kanaal, default

**Aanspreektitel**:
De aanhef die de inwoner wil gebruiken in brieven en berichten, uit een gesloten lijst. Optioneel.
_Avoid_: Aanhef, titulatuur

**Voornaamwoorden**:
De voornaamwoorden waarmee de inwoner wil dat de gemeente naar hem verwijst, uit een gesloten lijst. Los van de aanspreektitel en niet gelijk aan het geslacht in de BRP. Optioneel.
_Avoid_: Pronouns, geslacht

## Verificatie

**Verificatie**:
Het vaststellen dat de inwoner eigenaar is van een contactgegeven. Zonder verificatie wordt een contactgegeven niet bewaard als contactgegeven van de inwoner.
_Avoid_: Validatie, bevestiging

**Geverifieerd op**:
Het moment waarop een contactgegeven voor het laatst is geverifieerd.
_Avoid_: Verificatiedatum

**Verificatiemethode**:
De manier waarop eigendom is vastgesteld: bevestigingscode per e-mail of sms, of aanlevering via een wallet.
_Avoid_: Verificatiebron

**Wallet-attestatie**:
Een door de inwoner gedeeld, door een wallet (bijvoorbeeld Yivi) afgegeven bewijs dat een contactgegeven van hem is. Telt als verificatie, zonder dat de gemeente zelf opnieuw verifieert.
_Avoid_: Credential

**Herbevestigingstermijn**:
De tijd waarna een inwoner een contactgegeven opnieuw moet bevestigen. De gemeente stelt deze in per type contactgegeven.
_Avoid_: Verlooptermijn, geldigheidsduur

## Bekend bij de gemeente

**Bekend contactgegeven**:
Een contactgegeven dat een TSA heeft aangeleverd en dat nog niet door de inwoner is geverifieerd. Het is alleen ter informatie en de inwoner kan het niet wijzigen via de service.
_Avoid_: Onbevestigd contactgegeven, TSA-gegeven

**Registratiebron**:
De omschrijving, voor de inwoner begrijpelijk, van waar een bekend contactgegeven geregistreerd staat en hoe en waar het te wijzigen is.
_Avoid_: Herkomst

# OpenVertaling

De **OpenVertaling** is een Nederlandse bijbelvertaling in hedendaags Nederlands, in de lijn
van de Statenvertaling: het Oude en Nieuwe Testament en de apocriefe boeken, met de
kanttekeningen van de Statenvertalers. Lezen, zoeken en luisteren kan op
[openvertaling.nl](https://openvertaling.nl).

Deze repository bevat de actuele tekst als JSON, zodat iedereen hem kan gebruiken in eigen
software, onderzoek of uitgaven. OpenWoord, de parafrase in eenvoudiger taal, staat apart, in
[open-vertaling-parafrase](https://github.com/code4missions/open-vertaling-parafrase).

## Licentie

De tekst van de OpenVertaling, met kopjes, samenvattingen, inleidingen en kanttekeningen,
valt onder **CC0 1.0**: hij is vrij van auteursrecht. Je mag hem kopiëren, bewerken, drukken
en verspreiden, ook commercieel, zonder toestemming te vragen (zie [LICENSE](LICENSE)).
Een bronvermelding ("OpenVertaling, openvertaling.nl") stellen wij op prijs, maar is niet
verplicht.

Twee onderdelen hebben een eigen bron en eigen voorwaarden:

| Onderdeel | Bron | Licentie |
|---|---|---|
| `parallelle-plaatsen.json` | UBS Parallel Passage Database, © 2023 United Bible Societies | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.nl) |
| `grondtekst/` (Hebreeuws en Aramees) | Westminster Leningrad Codex (publiek domein), met de morfologie van de Open Scriptures Hebrew Bible | morfologie: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.nl) |
| `grondtekst/` (Grieks, Nieuwe Testament) | Textus Receptus, editie Scrivener | publiek domein |
| `grondtekst/` (Latijn, 4 Ezra) | Clementijnse Vulgaat | publiek domein |

`sv1888` is de gangbare tekst van de Statenvertaling (de veldnaam is gebleven; vaak ‘de editie van 1888’ genoemd, maar de volledige uitgave verscheen in 1886); de kanttekeningen in `sv1888` zijn die van de Statenvertalers, in nieuwe spelling naar de druk van 1657. Die tekst is vers voor vers getoetst aan de eerste druk van 1637 en aan de grondtekst; hoe dat is gedaan, staat op [De Statenvertaling en haar uitgaven](https://openvertaling.nl/views/statenvertaling/statenvertaling.view.html). Waar de gangbare tekst afweek van de druk van 1637 en de grondtekst, volgt de OpenVertaling de druk van 1637; sinds 24 december 2026 zijn die plaatsen (443 verzen) ook in de verzen van `sv1888` hersteld. Ook de kanttekeningen in `sv1888` zijn toen hersteld op de plaatsen waar zij afweken van de drukken (1.809 kanttekeningen).

## Wat staat waar

```
versie.json                 het versienummer van deze export, met aantallen
boeken.json                 de 82 boeken in volgorde, met aantal hoofdstukken en verzen
boeken/<slug>.json          één bestand per boek: de tekst met alles wat erbij hoort
grondtekst/<slug>.json      de grondtekst per vers, woord voor woord
parallelle-plaatsen.json    parallelle plaatsen per vers (UBS)
usfm/<nr>-<CODE>.usfm       de tekst met kanttekeningen als USFM, één bestand per boek
usx/<CODE>.usx              dezelfde tekst als USX, één bestand per boek
osis/<nr>-<Code>.xml        dezelfde tekst als OSIS, één bestand per boek
osis/nldov.conf             voorstel voor het .conf-bestand van een SWORD-module
```

De `slug` is de naam van het boek in kleine letters zonder spaties: `genesis`, `1samuel`,
`johannes`, `openbaring`. `boeken.json` geeft ze allemaal. `testament` is `OT`, `NT` of `AP`
(de apocriefe boeken).

In `versie.json` staan `version` (het versienummer) en de aantallen boeken,
hoofdstukken, verzen, kanttekeningen en verwijzingen. Wie de tekst overneemt, kan aan
`version` zien of er iets nieuws is.

### Een boek: `boeken/<slug>.json`

```json
{
    "book": { "slug": "johannes", "name": "Johannes", "testament": "NT", "order": 59 },
    "intro": "De inleiding op het boek …",
    "chapters": [
        {
            "chapter": 3,
            "summary": "1 Christus onderwijst Nicodemus …",
            "headings": [ { "verse": 1, "title": "Het gesprek met Nicodemus" } ],
            "verses": [
                {
                    "verse": 16,
                    "text": "Want zo lief heeft God de wereld gehad, …",
                    "html": "<sup class=\"note-marker\" data-note=\"o\">o</sup><span class=\"god-speaks\"><i> Want zo lief …</i></span>",
                    "sv1888": "Want alzo lief heeft God de wereld gehad, …",
                    "notes": [
                        { "marker": "o", "kind": "crossref", "text": "Rom. 5:8 en 8:31, 1 Joh. 4:9.", "sv1888": "…" },
                        { "marker": "29", "kind": "explanatory", "text": "Gr. kosmos (κόσμος), wereld. …", "sv1888": "…" }
                    ],
                    "references": [
                        { "marker": "o", "book": "romeinen", "chapter": 5, "verse": 8, "verseEnd": null }
                    ]
                }
            ]
        }
    ]
}
```

| Veld | Betekenis |
|---|---|
| `intro` | De inleiding op het boek (kan `null` zijn). |
| `summary` | De inhoudsopgave boven het hoofdstuk. |
| `headings` | De kopjes boven de tekstgedeelten; `verse` is het vers waar het kopje vóór staat. |
| `text` | De verstekst als platte tekst. |
| `html` | Dezelfde tekst met opmaak, zie hieronder. |
| `sv1888` | Hetzelfde vers in de gangbare tekst van de Statenvertaling (kan `null` zijn). |
| `notes` | De kanttekeningen bij het vers, in volgorde. `marker` is het teken in de tekst; `kind` is `crossref` (een verwijzing naar andere bijbelplaatsen), `explanatory` (uitleg) of `other`. `text` is de kanttekening in hedendaags Nederlands, `sv1888` de kanttekening van de Statenvertalers in nieuwe spelling, naar de druk van 1657. |
| `references` | De bijbelplaatsen uit de verwijzende kanttekeningen, ontleed: boek (slug), hoofdstuk, vers en eventueel het laatste vers van een reeks. `verse` is `null` als naar een heel hoofdstuk verwezen wordt. |

### De opmaak in `html`

In `html` staan alleen deze elementen:

- `<sup class="note-marker" data-note="o">o</sup>`: de plek van een kanttekening; `data-note`
  is de `marker` van de kanttekening.
- `<span class="ov-added">…</span>`: een woord dat niet in de grondtekst staat en voor de
  leesbaarheid is toegevoegd. Op de site kan de lezer zulke woorden tussen [ ] zetten.
- `<span class="god-speaks">`, `<span class="direct-speech">` en verwante klassen: wie er spreekt.
- `<i>`, `<em>`, `<b>`, `<strong>` en `<br>`.

Wie alleen de tekst nodig heeft, gebruikt `text`.

### De Godsnaam en andere namen

De tekst staat hier in de **bronvorm**: de Godsnaam als `JAHWEH` en de naam `Jezus`. Op
openvertaling.nl kiest de lezer zelf hoe hij die leest (HEERE, HEER, JAHWEH, YHWH en andere
vormen; Jezus, Jeshua of Yeshua; Christus of Messias; dodenrijk, hel, Seol of Hades) en de
site zet de tekst bij het tonen om. De standaard op de site is HEERE. Maten en gewichten
staan in de tekst zoals de Bijbel ze noemt (el, talent); de site rekent ze desgewenst om.

Wil je de tekst met een van die keuzes al toegepast, gebruik dan de
[API van openvertaling.nl](https://openvertaling.nl/views/api/api.view.html) (gratis, met
een sleutel) of de [downloadpagina](https://openvertaling.nl/views/download/download.view.html)
(txt, csv, json, pdf en epub).

### De grondtekst: `grondtekst/<slug>.json`

Per vers de woorden van de grondtekst, in de volgorde van de grondtekst. Elk vers staat op
één regel.

```json
{"verse":16,"language":"grc","words":[{"woord":"ουτως","strong":"G3779","morf":"ADV","vertaling":"zo","vertalingBron":"ov"}, …]}
```

`language` is `he` (Hebreeuws), `arc` (Aramees), `grc` (Grieks) of `la` (Latijn). Per woord
is alleen `woord` altijd gevuld; verder `translit`, `lemma`, `strong` (Strong-nummer), `morf`
(morfologische code: OSHB voor het Hebreeuws, Robinson voor het Grieks) en `vertaling` (het
Nederlandse woord uit de OpenVertaling bij dit grondwoord). `vertalingBron` zegt waar die
vertaling vandaan komt: `ov` (uit de koppeling met de verstekst), `bron` of `redactie`.

De grondtekst van de Griekse apocriefe boeken ontbreekt in deze export.

### USFM, USX en OSIS: `usfm/`, `usx/` en `osis/`

Voor bijbelprogramma's staat de tekst ook in de formaten waarin die een vertaling
inlezen: [USFM](https://ubsicap.github.io/usfm/) 3.0 (Paratext, eBible.org),
[USX](https://ubsicap.github.io/usx/) 3.0 (de XML-vorm van USFM: Paratext, Digital Bible
Library) en [OSIS](https://wiki.crosswire.org/OSIS_Bibles) 2.1.1 (CrossWire, SWORD). Eén
bestand per boek, met de gangbare boekcodes (`01-GEN.usfm`, `GEN.usx`, `44-John.xml`). Elk
USX- en OSIS-bestand is een volledig document en geldig volgens het schema.

De USX-bestanden hebben dezelfde opbouw en dezelfde markeringen als de USFM-bestanden: de
`style` van een element is de USFM-markering uit de tabel hieronder (`<para style="s1">`,
`<note style="f">`, `<char style="nd">`). Alleen de regels `\usfm`, `\ide` en `\rem` met
de naam en de licentie ontbreken er.

Anders dan in `boeken/` staat de tekst hier in de **standaardweergave** van de site: de
Godsnaam als HEERE, met Jezus en Christus. Een programma neemt immers één vaste tekst op.

| Onderdeel | USFM | OSIS |
|---|---|---|
| Inleiding op het boek | `\ip` | `<div type="introduction">` |
| Inhoudsopgave boven het hoofdstuk | `\cd` | `<title type="scope">` |
| Kopje | `\s1` | `<title>` |
| Kanttekening met uitleg | `\f + \fr … \ft … \f*` | `<note type="explanation">` |
| Verwijzende kanttekening | `\x + \xo … \xt … \x*` | `<note type="crossReference">` |
| Toegevoegd woord | `\add … \add*` | `<transChange type="added">` |
| De Godsnaam | `\nd HEERE\nd*` | `<divineName>` |
| Letter van een acrostichon (Psalm 119) | `\qac … \qac*` | `<hi type="acrostic">` |

De kanttekeningen staan op de plek van hun teken in het vers; in OSIS draagt `n` het teken
van de Statenvertaling. Niet in deze bestanden: de gangbare Statenvertaling (`sv1888`), de grondtekst, de
parallelle plaatsen en wie er spreekt. Alles in `usfm/`, `usx/` en `osis/` valt dus onder CC0.

De boeken volgen de indeling en de versnummers van de Statenvertaling. Bij de apocriefe
boeken: 3 Ezra is `1ES`/`1Esd`, 4 Ezra is `2ES`/`2Esd`, Esther (apocrief) is `ESG`/`EsthGr`
met de hoofdstukken 10 tot en met 16 (`EsthGr` en niet `AddEsth`: zo past het boek in de
versificatie NRSVA van SWORD). Het Gebed van Azaria (vers 24–50) en het Gezang in de
vuuroven (vers 51–90) staan samen in één bestand (`S3Y`, `PrAzar`), met hun eigen versnummers.

In de bestanden per boek staat geen versienummer; dat staat in `versie.json` en in
`osis/nldov.conf`. Wie de hele tekst als één OSIS-bestand nodig heeft, kan de
`<div type="book">` van elk bestand achter elkaar in één `<osisText>` zetten, of het bij ons
opvragen.

### Parallelle plaatsen: `parallelle-plaatsen.json`

Per vers de parallelle plaatsen: parallelle geschiedenissen (Koningen en Kronieken, de
evangeliën) en aanhalingen van het Oude Testament in het Nieuwe. Dit bestand valt onder
CC BY-SA 4.0 en niet onder CC0; neem je het over, vermeld dan de bron.

## Versies

De OpenVertaling wordt doorlopend verbeterd. Elke gepubliceerde wijziging hoogt het
versienummer op (1.0.58 → 1.0.59). `versie.json` zegt welke versie hier staat. Deze repository wordt regelmatig bijgewerkt vanaf
openvertaling.nl; de geschiedenis van deze repository laat per vers zien wat er veranderd is.

De tekst op openvertaling.nl is de bron. Deze bestanden worden daaruit gemaakt; een
wijziging die hier rechtstreeks wordt gedaan, gaat bij de volgende export verloren.

## Meewerken

Een fout gezien, of een betere vertaling? Dien een voorstel in op
[openvertaling.nl](https://openvertaling.nl): open het vers en kies "Revisie voorstellen".
Elk voorstel wordt beoordeeld en je krijgt bericht over de uitkomst. Een issue in deze
repository mag ook, of een mail naar [info@openvertaling.nl](mailto:info@openvertaling.nl).

## Over het project

De OpenVertaling is een initiatief van William Carey Missions en uitgeverij Didache, samen
met HelderGeluid. Meer op [openvertaling.nl](https://openvertaling.nl/views/over/over.view.html).

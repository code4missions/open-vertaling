# OpenVertaling

*This readme is also available in Dutch: [Nederlands](README.md).*

The **OpenVertaling** is a Dutch Bible translation in present-day Dutch, in the line of the
Statenvertaling (the Dutch Authorised Version): the Old and New Testaments and the
apocryphal books, with the annotations of the Statenvertalers. You can read, search and
listen at [openvertaling.nl](https://openvertaling.nl).

This repository holds the current text as JSON, so that anyone can use it in their own
software, research or publications. OpenWoord, the paraphrase in simpler language, is kept
separately in
[open-vertaling-parafrase](https://github.com/code4missions/open-vertaling-parafrase).

## Licence

The text of the OpenVertaling, with headings, summaries, introductions and annotations, is
released under **CC0 1.0**: it is free of copyright. You may copy it, adapt it, print it and
distribute it, including commercially, without asking permission (see [LICENSE](LICENSE)).
We appreciate an attribution ("OpenVertaling, openvertaling.nl"), but it is not required.

Two parts have their own source and their own terms:

| Part | Source | Licence |
|---|---|---|
| `parallelle-plaatsen.json` | UBS Parallel Passage Database, © 2023 United Bible Societies | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) |
| `grondtekst/` (Hebrew and Aramaic) | Westminster Leningrad Codex (public domain), with the morphology of the Open Scriptures Hebrew Bible | morphology: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| `grondtekst/` (Greek, New Testament) | Textus Receptus, Scrivener edition | public domain |
| `grondtekst/` (Latin, 4 Ezra) | Clementine Vulgate | public domain |

The text of the Statenvertaling in the 1888 edition (`sv1888`) is in the public domain. That
edition has been checked verse by verse against the first edition of 1637 and against the
source text; how that was done is described at
[De Statenvertaling en haar uitgaven](https://openvertaling.nl/views/statenvertaling/statenvertaling.view.html)
(in Dutch). `sv1888` gives that edition as it stands; where it differs from the 1637 edition
and the source text, the OpenVertaling follows the 1637 edition.

## What is where

```
versie.json                 the version number of this export, with counts
versies.json                all versions, newest first, with what changed
boeken.json                 the 82 books in order, with the number of chapters and verses
boeken/<slug>.json          one file per book: the text with everything that belongs to it
grondtekst/<slug>.json      the source text per verse, word by word
parallelle-plaatsen.json    parallel passages per verse (UBS)
usfm/<nr>-<CODE>.usfm       the text with annotations as USFM, one file per book
osis/<nr>-<Code>.xml        the same text as OSIS, one file per book
osis/nldov.conf             a proposed .conf file for a SWORD module
```

The `slug` is the name of the book in lowercase without spaces: `genesis`, `1samuel`,
`johannes`, `openbaring`. `boeken.json` lists them all. `testament` is `OT`, `NT` or `AP`
(the apocryphal books).

In `versie.json` you will find `version` (the version number), `publishedAt` (when that
version appeared, UTC), `message` (what changed in that version) and the counts of books,
chapters, verses, annotations and cross-references. If you reuse the text, `version` tells
you whether there is anything new.

### A book: `boeken/<slug>.json`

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

| Field | Meaning |
|---|---|
| `intro` | The introduction to the book (may be `null`). |
| `summary` | The table of contents above the chapter. |
| `headings` | The headings above the passages; `verse` is the verse the heading comes before. |
| `text` | The verse text as plain text. |
| `html` | The same text with markup, see below. |
| `sv1888` | The same verse in the Statenvertaling, 1888 edition (may be `null`). |
| `notes` | The annotations on the verse, in order. `marker` is the sign in the text; `kind` is `crossref` (a reference to other Bible passages), `explanatory` (explanation) or `other`. `text` is the annotation in present-day Dutch, `sv1888` the annotation as the 1888 edition has it. |
| `references` | The Bible passages from the cross-referencing annotations, parsed: book (slug), chapter, verse and, if applicable, the last verse of a range. `verse` is `null` when a whole chapter is referenced. |

### The markup in `html`

`html` contains only these elements:

- `<sup class="note-marker" data-note="o">o</sup>`: the place of an annotation; `data-note`
  is the `marker` of the annotation.
- `<span class="ov-added">…</span>`: a word that is not in the source text and has been
  added for readability. On the site the reader can put such words between [ ].
- `<span class="god-speaks">`, `<span class="direct-speech">` and related classes: who is
  speaking.
- `<i>`, `<em>`, `<b>`, `<strong>` and `<br>`.

If you only need the text, use `text`.

### The divine name and other names

The text is given here in its **source form**: the divine name as `JAHWEH` and the name
`Jezus`. On openvertaling.nl the reader chooses how to read them (HEERE, HEER, JAHWEH, YHWH
and other forms; Jezus, Jeshua or Yeshua; Christus or Messias; dodenrijk, hel, Seol or
Hades) and the site converts the text when displaying it. The default on the site is HEERE.
Weights and measures appear in the text as the Bible names them (cubit, talent); the site
converts them if desired.

If you want the text with one of those choices already applied, use the
[API of openvertaling.nl](https://openvertaling.nl/views/api/api.view.html) (free, with a
key) or the [download page](https://openvertaling.nl/views/download/download.view.html)
(txt, csv, json, pdf and epub).

### The source text: `grondtekst/<slug>.json`

For each verse, the words of the source text, in the order of the source text. Each verse is
on one line.

```json
{"verse":16,"language":"grc","words":[{"woord":"ουτως","strong":"G3779","morf":"ADV","vertaling":"zo","vertalingBron":"ov"}, …]}
```

`language` is `he` (Hebrew), `arc` (Aramaic), `grc` (Greek) or `la` (Latin). Only `woord` is
always present per word; besides it `translit`, `lemma`, `strong` (Strong's number), `morf`
(morphological code: OSHB for Hebrew, Robinson for Greek) and `vertaling` (the Dutch word of
the OpenVertaling for this source word). `vertalingBron` says where that translation comes
from: `ov` (from the link with the verse text), `bron` or `redactie`.

The source text of the Greek apocryphal books is missing from this export.

### USFM and OSIS: `usfm/` and `osis/`

For Bible programs, the text is also provided in the two formats in which they read a
translation: [USFM](https://ubsicap.github.io/usfm/) 3.0 (Paratext, eBible.org) and
[OSIS](https://wiki.crosswire.org/OSIS_Bibles) 2.1.1 (CrossWire, SWORD). One file per book,
with the usual book codes (`01-GEN.usfm`, `44-John.xml`). Each OSIS file is a complete
document and valid against the schema.

Unlike in `boeken/`, the text here is in the **default rendering** of the site: the divine
name as HEERE, with Jezus and Christus. A program does, after all, store one fixed text.

| Part | USFM | OSIS |
|---|---|---|
| Introduction to the book | `\ip` | `<div type="introduction">` |
| Table of contents above the chapter | `\cd` | `<title type="scope">` |
| Heading | `\s1` | `<title>` |
| Explanatory annotation | `\f + \fr … \ft … \f*` | `<note type="explanation">` |
| Cross-referencing annotation | `\x + \xo … \xt … \x*` | `<note type="crossReference">` |
| Added word | `\add … \add*` | `<transChange type="added">` |
| The divine name | `\nd HEERE\nd*` | `<divineName>` |
| Letter of an acrostic (Psalm 119) | `\qac … \qac*` | `<hi type="acrostic">` |

The annotations are placed where their sign stands in the verse; in OSIS, `n` carries the
sign of the Statenvertaling. Not included in these files: the Statenvertaling 1888, the
source text, the parallel passages and who is speaking. Everything in `usfm/` and `osis/`
therefore falls under CC0.

The books follow the arrangement and verse numbers of the Statenvertaling. For the
apocryphal books: 3 Ezra is `1ES`/`1Esd`, 4 Ezra is `2ES`/`2Esd`, Esther (apocryphal) is
`ESG`/`AddEsth` with chapters 10 to 16. The Prayer of Azariah (verses 24–50) and the Song of
the Three Holy Children (verses 51–90) are together in one file (`S3Y`, `PrAzar`), with their
own verse numbers.

The files per book carry no version number; it is in `versie.json` and in `osis/nldov.conf`.
If you need the whole text as one OSIS file, you can put the `<div type="book">` of each file
one after another in a single `<osisText>`, or ask us for it.

### Parallel passages: `parallelle-plaatsen.json`

Per verse the parallel passages: parallel histories (Kings and Chronicles, the gospels) and
quotations of the Old Testament in the New. This file falls under CC BY-SA 4.0 and not under
CC0; if you reuse it, state the source.

## Versions

The OpenVertaling is improved continuously. Every published change raises the version number
(1.0.58 → 1.0.59). `versie.json` says which version is here, `versies.json` what changed per
version. This repository is updated regularly from openvertaling.nl; the history of this
repository shows per version what changed.

The text at openvertaling.nl is the source. These files are generated from it; a change made
here directly is lost in the next export.

## Contributing

Spotted an error, or a better translation? Submit a proposal at
[openvertaling.nl](https://openvertaling.nl): open the verse and choose "Revisie
voorstellen" (propose a revision). Every proposal is reviewed and you are notified of the
outcome. An issue in this repository is fine too, or an email to
[info@openvertaling.nl](mailto:info@openvertaling.nl).

## About the project

The OpenVertaling is an initiative of William Carey Missions and publisher Didache, together
with HelderGeluid. More at
[openvertaling.nl](https://openvertaling.nl/views/over/over.view.html).

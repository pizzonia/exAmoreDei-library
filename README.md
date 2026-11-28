# Ex Amore Dei — content library

Catholic texts or texts of Catholic origin for the **Ex Amore Dei** app, published as a content
repository of the [GitDocRead content specification 1.0](https://github.com/pizzonia/gitdocread)
(`gitdocread.yaml`, `works/<work>/<language>/<edition>/`).

**Content policy**: only Catholic texts or texts of Catholic origin; every text of Divinum
Officium is accepted (GitDocRead requirement SYS025).

## Contents

| Work | Kind | Editions | Source | License |
|------|------|----------|--------|---------|
| `bible` | scripture | **la** Biblia Sacra Vulgata Clementina (73 books), **en** Douay-Rheims, Challoner revision (73 books) | [open-bibles](https://github.com/seven1m/open-bibles) | public domain |
| `bible` | scripture | **it** La Sacra Bibbia, translation by Antonio Martini (73 books, 1769–1781), with Martini's notes | [Scrutatio](https://www.scrutatio.it/bibbia/lettura/it/martini), extracted 2026-11 | public domain |
| `bible` (psalter) | scripture | psalter of the Roman Breviary (150 psalms): **la**, **it**, **en**, **he** | [Divinum Officium](https://github.com/DivinumOfficium/divinum-officium) | MIT |
| `our-father`, `hail-mary`, `gloria-patri`, `apostles-creed`, `confiteor`, `te-deum`, `requiem-aeternam`, `fidelium-animae`, `deus-in-adjutorium` | prayer, creed, hymn, liturgy | la, it, en | Divinum Officium | MIT |
| `alma-redemptoris-mater`, `ave-regina-caelorum`, `regina-caeli`, `salve-regina` | hymn (Marian antiphons) | la, it, en | Divinum Officium | MIT |
| `ordo-missae` | liturgy | la, it, en | Divinum Officium | MIT |
| `baltimore-catechism` | catechism | en (No. 1, 1885) | [Project Gutenberg #14551](https://github.com/GITenberg/A-Catechism-of-Christian-Doctrine_14551) | public domain |
| `pius-x-catechism-1905` | catechism | **it** Compendio della dottrina cristiana (Roma, 1905): Prime nozioni, Catechismo breve, Catechismo maggiore of Saint Pius X (993 questions), Istruzione sopra le feste, Breve storia della religione, Orazioni | [it.wikisource.org](https://it.wikisource.org/wiki/Compendio_della_dottrina_cristiana), proofread transcription; about 45 errors corrected on the scan | public domain |

The Bible editions use the numbering of the Clementine Vulgate (`vul-clementine`), except the
Martini Bible, whose numbering (as published by Scrutatio) differs in 102 psalms and 12 other
chapters (psalm titles joined to the first verse, verse divisions moved): it has its own
versification file, `works/bible/it/martini/martini.vrs`, derived by aligning its verses with the
Clementine Vulgate, so that the parallel view and references in Hebrew numbering work.

## Licenses

- Texts of Divinum Officium: MIT License, © Divinum Officium project —
  [LICENSES/MIT-DivinumOfficium.txt](LICENSES/MIT-DivinumOfficium.txt).
- Clementine Vulgate, Douay-Rheims, Baltimore Catechism, Compendio della dottrina cristiana (1905): public domain.
- The license of every edition is also given in its `edition.yaml` (`copyright`, `license`, `source`).
- Manifests and this README: CC0-1.0.

## How it is built

All files under `works/` and `gitdocread.yaml` are generated; do not edit them by hand.

```bash
python3 -I tools/import/build_library.py SOURCES_DIR /path/to/examoredei-library
python3 tools/validate_content.py /path/to/examoredei-library --update-hashes
```

(commands of the [gitdocread](https://github.com/pizzonia/gitdocread) repository). Sources used
for this version:

| Source | Commit |
|--------|--------|
| Divinum Officium | `d6c806624c9dcff6c715ef2d4abc3c9dee25d412` |
| open-bibles | `8b330654ade69f7c96268c761da18dc83a1f49b7` |
| gitdocread (converters, branch `dev`) | `c230e7c` |
| it.wikisource.org (Compendio 1905) | pages of `Indice:Compendio della dottrina cristiana, Roma, 1905.djvu` read on 2026-11-28 with `tools/import/pius_x.py` |
| Scrutatio (Martini Bible) | pages read on 2026-11-26 with `tools/import/scrutatio.py`; versification by `packages/gitdocread/tool/derive_vrs.dart` |

## Known limits

- **Parts that vary by day** (introit, collect, readings, …) are not in the Ordinary of the Mass.
- **Parallel view**: every work with several languages can be read in parallel. Translations are
  numbered as the Latin text (automatic alignment, division by division in the Ordinary of the
  Mass); a unit with a letter (e.g. `incipit.33a`) has no Latin counterpart. Where the texts really
  differ, the parallel view shows a missing cell: in the Ordinary, the Italian text abridges the
  server's Confiteor (`incipit.17`–`19`), the English one adds the blessing of the incense
  (`incipit.33a`–`33b`) and lacks the first incensation.
- Texts proper to other rites (Cistercian, 1570, 1960), marked as variants in Divinum Officium, are
  left out.
- Prayers are divided into stanzas (one unit per stanza; one per line in psalmodic texts).

- **Martini Bible**: the text is as published by Scrutatio. In Psalm 92:1 the words "Il Signore
  regnò, si è vestito di gloria…" (Vulgate *Dominus regnavit, decorem indutus est*) are missing
  from the source. The versification maps whole verses: where a Martini verse holds half of a
  Vulgate verse (e.g. Psalm 50:1–2 = Vulgate 50:1–3), the parallel view aligns it with the whole
  verse. Martini's notes are footnotes on the first verse they comment; the summary of a
  chapter is a section heading. Scrutatio shows on the page of book *b*, chapter *c* the summary
  of book *c*, chapter *b*: the extractor takes each summary from that page, so 616 of the 1,334
  chapters have their summary; the others (e.g. Psalms after 73) cannot be recovered from the
  site and have none.

- **Compendio della dottrina cristiana (1905)**: the questions are not numbered in the book;
  here they are numbered in order within each part (Catechismo maggiore 1–993, as in the usual
  editions). The text of Wikisource was collated with the transcription of clerus.org
  (maranatha.it) and with an OCR of the scan; the errors found were checked on the scan and
  corrected (list in `tools/import/pius_x.py`). Some misprints of the book are kept (e.g.
  "disperazione delle salute").

## Planned

- Catechism of Saint Pius X of 1912 (*Catechismo della dottrina cristiana*, 433 questions): no
  digital source of the 1912 text was found; the editions online reproduce later revisions
  (e.g. Libreria Editrice Vaticana 1959, with the eucharistic fast of 1957 and the Concordat of
  1929).
- Ricciotti Bible: under copyright until 2034 (Giuseppe Ricciotti died in 1964); not included.

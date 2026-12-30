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
| `bible` | scripture | **he** Masoretic text of the Hebrew Bible after the Leningrad Codex (39 books, Hebrew numbering): consonants, vowel points and accents; ketiv in parentheses, qere in square brackets; open and closed paragraphs marked פ and ס | [Unicode/XML Leningrad Codex](https://tanach.us/) (UXLC 2.6, October 2026), converted by `tools/import/masoretic.py` | public domain (the text may be copied without restriction) |
| `bible` (psalter) | scripture | psalter of the Roman Breviary (150 psalms): **la**, **it**, **en**, **he** | [Divinum Officium](https://github.com/DivinumOfficium/divinum-officium) | MIT |
| `our-father`, `hail-mary`, `gloria-patri`, `apostles-creed`, `confiteor`, `te-deum`, `requiem-aeternam`, `fidelium-animae`, `deus-in-adjutorium` | prayer, creed, hymn, liturgy | la, it, en | Divinum Officium | MIT |
| `alma-redemptoris-mater`, `ave-regina-caelorum`, `regina-caeli`, `salve-regina` | hymn (Marian antiphons) | la, it, en | Divinum Officium | MIT |
| `ordo-missae` | liturgy | la, it, en | Divinum Officium | MIT |
| `missale-romanum-1962` | liturgy | la, it, en | Divinum Officium (proper of the Mass and calendar, rubrics of 1960) | MIT |
| `adoro-te-devote`, `gratias-tibi-ago`, `transfige` (thanksgiving after Communion), `pange-lingua`, `veni-creator`, `veni-sancte-spiritus` (sequence), `ave-maris-stella`, `vexilla-regis`, `cor-arca-legem` (Sacred Heart) | hymn, prayer | la, it, en | Divinum Officium | MIT |
| Prayers before and after Communion (`oratio-s-thomae-ante-communionem`, `oratio-s-ambrosii-ad-mensam`, `anima-christi`, `en-ego`, `comunione-spirituale`, `preghiera-dopo-la-comunione`), to the Holy Spirit (`veni-sancte-spiritus-reple`), to Our Lady (`angelus`, `memorare`, `sub-tuum-praesidium`, `litany-of-loreto`), to St Joseph (`a-te-o-beato-giuseppe`), to the Sacred Heart (`consacrazione-al-sacro-cuore`) | prayer | la and/or it | *Raccolta di orazioni e pie opere*, Roma 1898 ([archive.org](https://archive.org/details/raccoltaorazioni0000less)), checked on the scan | public domain |
| `litany-of-st-joseph`, `litany-of-the-sacred-heart`, `rorate-caeli`, `attende-domine`, `ave-verum` | prayer, hymn | la, it | *Liber Usualis*, 1913 ([archive.org](https://archive.org/details/7liber-usualis-1913)), checked on the scan | public domain |
| `litany-of-the-holy-name`, `litany-of-the-saints` | prayer | la, it (new translation, 2026) | *Enchiridion indulgentiarum*, 1952, n. 114, compared with the *Raccolta* of 1898 (Holy Name); Divinum Officium, Breviary of the Rogation days (Saints, complete form with Psalm 69 and the orations) | public domain; Italian CC0 |
| `o-salutaris-hostia` | hymn | la, it (verse paraphrase) | Compendio della dottrina cristiana, 1905 | public domain |
| `adoremus-in-aeternum`, `o-sanctissima`, `christus-vincit` | hymn | la, it | traditional texts (Canzoniere della Tradizione, 2014) | public domain |
| `canti-tradizionali` | hymn | it: 16 traditional songs to Jesus and Mary (*Noi vogliam Dio*, *Mira il tuo popolo*, *O bella mia speranza*, *Andrò a vederla un dì*, …) | Canzoniere della Tradizione, 2014 | public domain |
| `ora-santa-gemma` | prayer | **it** L’Ora Santa praticata da santa Gemma Galgani: an hour of prayer with Jesus in Gethsemane (method of Blessed Elena Guerra, from her prayer book *Preghiamo*), with two prayers composed by Saint Gemma | booklet “L’Ora Santa … praticata da s. Gemma Galgani” (soldatibva.it, 2018); only the texts of Elena Guerra († 1914) and Saint Gemma († 1903), not the additions of the booklet | public domain |
| `baltimore-catechism` | catechism | en (No. 1, 1885) | [Project Gutenberg #14551](https://github.com/GITenberg/A-Catechism-of-Christian-Doctrine_14551) | public domain |
| `pius-x-catechism-1905` | catechism | **it** Compendio della dottrina cristiana (Roma, 1905): Prime nozioni, Catechismo breve, Catechismo maggiore of Saint Pius X (993 questions), Istruzione sopra le feste, Breve storia della religione, Orazioni | [it.wikisource.org](https://it.wikisource.org/wiki/Compendio_della_dottrina_cristiana), proofread transcription; about 45 errors corrected on the scan | public domain |
| `montfort-vera-devozione` | spiritual | **fr** Traité de la vraie dévotion à la Sainte Vierge (Paris, Gaume, 1859); **en** A Treatise on the True Devotion to the Blessed Virgin, translated by F. W. Faber (London, 1863), with his preface | [fr.wikisource.org](https://fr.wikisource.org/wiki/Trait%C3%A9_de_la_vraie_d%C3%A9votion_%C3%A0_la_Sainte_Vierge), proofread transcription; [archive.org](https://archive.org/details/TreatiseTrueDevotionBlessedVirgin), OCR of three scans collated word by word (some errors may remain, chiefly in Latin); English units aligned on the French | public domain |
| `scintillae-ignatianae` | spiritual | **la** Scintillæ Ignatianæ: sayings of St Ignatius of Loyola for each day of the year, with a short consideration, gathered by Gabriel Hevenesi SJ (1 January to 28 June: reprint of Breslau, 1757; the rest of the year: Ratisbon, Pustet, 1919); **it** new translation (2026), aligned day by day and paragraph by paragraph for the parallel view | [archive.org](https://archive.org/details/jbc.bj.uj.edu.pl.NDIGSTDR021835) (Jagiellonian Library) and [ULB Tirol](https://ulb-digital.uibk.ac.at/content/structure/45381), transcribed from the scans | public domain; Italian CC0 |
| `delassus-problema-ora-presente` | theology | **it** Il problema dell'ora presente. Antagonismo tra due civiltà, of Mgr Henri Delassus (1904), Italian translation of Natale Reginato (Roma, Desclée, 1907, imprimatur): two parts in twelve sections and 121 chapters, with the summaries of the indexes, the epilogue and the appendix of documents; units: the paragraphs of each chapter | text of the two volumes (PDF, from the site L'Armeria) given by the owner of the library; paragraphs rebuilt from the printed lines, typing errors not corrected | public domain |
| `teresa-vida`, `teresa-fundaciones`, `teresa-camino`, `teresa-conceptos`, `teresa-moradas`, `teresa-exclamaciones` | spiritual | **es** St Teresa of Jesus: Libro de la vida, Libro de las fundaciones, Camino de perfección, Conceptos del amor de Dios, Las moradas, Exclamaciones, as edited by V. de la Fuente (Biblioteca de Autores Españoles, vol. 53, Madrid, 1861, 1877); **en** the Life translated by David Lewis (3rd edition, 1904), its paragraphs grouped under the Spanish ones | [archive.org](https://archive.org/details/bibliotecadeauto53madruoft), OCR of three scans collated word by word (a few errors in a thousand words may remain); [Project Gutenberg #8120](https://www.gutenberg.org/ebooks/8120) | public domain |
| `denzinger-bannwart` | magisterium | **la** Enchiridion symbolorum, definitionum et declarationum de rebus fidei et morum, ed. C. Bannwart (Freiburg, Herder, 1911): creeds, definitions and declarations of the Magisterium; units: DB numbers | [archive.org](https://archive.org/details/enchiridionsymbo00denz), OCR of the scan (about 95% of the DB numbers read; Greek columns, notes, indexes and appendix left out; not proofread) | public domain |

The Bible editions use the numbering of the Clementine Vulgate (`vul-clementine`), except the
Martini Bible, whose numbering (as published by Scrutatio) differs in 102 psalms and 12 other
chapters (psalm titles joined to the first verse, verse divisions moved): it has its own
versification file, `works/bible/it/martini/martini.vrs`, derived by aligning its verses with the
Clementine Vulgate, so that the parallel view and references in Hebrew numbering work.

## Licenses

- Texts of Divinum Officium: MIT License, © Divinum Officium project —
  [LICENSES/MIT-DivinumOfficium.txt](LICENSES/MIT-DivinumOfficium.txt).
- Clementine Vulgate, Douay-Rheims, Baltimore Catechism, Compendio della dottrina cristiana (1905): public domain.
- Italian translations marked `trad-2026` (of Latin prayers that have no public-domain Italian text in the sources): new translations prepared for this library, CC0-1.0.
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
| gitdocread (converters, branch `dev`) | `7f0b146` |
| it.wikisource.org (Compendio 1905) | pages of `Indice:Compendio della dottrina cristiana, Roma, 1905.djvu` read on 2026-11-28 with `tools/import/pius_x.py` |
| Scrutatio (Martini Bible) | pages read on 2026-11-26 with `tools/import/scrutatio.py`; versification by `packages/gitdocread/tool/derive_vrs.dart` |

## Known limits

- **Denzinger** (`denzinger-bannwart`): the text quality is **mediocre**. It comes from the OCR of the scans, not proofread: some numbers of the margins were not read (their text is joined to the preceding unit), there are frequent OCR errors and the Greek columns of the 1911 edition are lost. The OCR is to be redone (see the plan of gitdocread).
- **Parts that vary by day** (introit, collect, readings, …) are not in the Ordinary of the Mass: they are in
  the Missal of 1962 (`missale-romanum-1962`, one file per Mass, with the calendar in `calendar.yaml`);
  the Ordinary marks where they go. Votive Masses: only those that Divinum Officium has (Blessed Virgin,
  St Joseph, Passion, propagation of the faith, Mass for the dead).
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

- **Prayers and songs**: the Latin texts follow the editions of 1898 (Raccolta) and 1913 (Liber Usualis), so the
  Litany of Loreto has no invocations added after 1898 (*Mater boni consilii*, *Regina pacis*, …). Of the songbook
  *Canzoniere della Tradizione* only the traditional songs are here; the songs whose authors or dates could not be
  verified (e.g. *La creazione giubili*, *Madonna pellegrina*, *Te saeculorum principem*, by V. Genovesi, 1925) are in the
  private library only. Not yet included: the Supplica alla Madonna di Pompei, the consecration of mankind to the Sacred
  Heart (Leo XIII, 1899) and the Latin text of the prayer to St Joseph: no public-domain source was found.

## Planned

- Catechism of Saint Pius X of 1912 (*Catechismo della dottrina cristiana*, 433 questions): no
  digital source of the 1912 text was found; the editions online reproduce later revisions
  (e.g. Libreria Editrice Vaticana 1959, with the eucharistic fast of 1957 and the Concordat of
  1929).
- Ricciotti Bible: under copyright until 2034 (Giuseppe Ricciotti died in 1964); not included.

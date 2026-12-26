# biblematedata-mapping-HALOT-CHALOT-BDBE-BDAG-LSJ

Headword and Extended Strong's (`eStrong`) mappings linking **BDBE**, **CHALOT**, **HALOT**, **BDAG**, and **LSJ** lexicon entries to BibleMate's original Hebrew/Aramaic and Greek morphology data.

## About the BibleMate AI Projects

This dataset extends [BibleMateData](https://github.com/eliranwong/biblematedata), which is part of the broader [BibleMate AI](https://github.com/eliranwong/biblemate) ecosystem, and is designed to work alongside:

- [BibleMate Web](https://github.com/eliranwong/biblemateweb) ([Web Demo](https://app.biblemate.ai))
- [BibleMate Agentic Workspace](https://github.com/eliranwong/biblemate-agentic-workspace)

The underlying Hebrew/Aramaic and Greek biblical materials are built on two open-source projects:

- [OpenHebrewBible](https://github.com/eliranwong/OpenHebrewBible)
- [OpenGNT](https://github.com/eliranwong/OpenGNT)

### Example Use Case: Lexicon Lookup

Developers can use these mappings to link morphological word occurrences directly to multiple standard lexicons (e.g., **BDBE**, **CHALOT**, **HALOT**, **BDAG**, **LSJ**) in a unified lexicon lookup interface:

<img width="2420" height="1366" alt="lexicon_lookup" src="https://github.com/user-attachments/assets/38bda3a8-d34a-4969-ad06-80171607c4bb" />

---

## Repository Structure

```text
.
├── README.md
├── data/
│   ├── Morphology.lexicon          # SQLite database with Lexicon and Mapping tables
│   └── morphology.tsv              # Word-level OT/NT morphology & lexicon mapping export (564,594 rows)
├── lexicon_mapping/
│   ├── BDBE.tsv                    # BDBE ID -> eStrong, lexeme (9,514 entries)
│   ├── CHALOT.tsv                  # CHALOT ID -> eStrong, lexeme (9,067 entries)
│   ├── HALOT.tsv                   # HALOT ID -> eStrong, lexeme (9,286 entries)
│   ├── BDAG.tsv                    # BDAG ID -> eStrong, lexeme (8,256 entries)
│   ├── LSJ.tsv                     # LSJ ID -> eStrong, lexeme (140,969 entries)
│   └── TBESH_TBESG_downloaded_2026-11-18/
│       ├── 000-TBESH - Translators Brief lexicon of Extended Strongs for Hebrew - STEPBible.org CC BY.txt
│       └── 000-TBESG - Translators Brief lexicon of Extended Strongs for Greek - STEPBible.org CC BY.txt
├── full_audits/
│   ├── audit_report.md             # Full context-specific audit summary (1,188,287 word rows)
│   ├── valid_multi_ids.md          # Documentation of remaining valid multi-ID mappings
│   ├── morphology.tsv              # Audited OT/NT word-level mappings (564,594 rows)
│   ├── morphologyLXX.tsv           # Audited LXX word-level mappings (623,693 rows)
│   ├── changes_morphology.tsv      # Before/after changelog for OT/NT audit fixes
│   └── changes_morphologyLXX.tsv   # Before/after changelog for LXX audit fixes
├── hebrew_lexicon_mapping_process.md
├── greek_lexicon_mapping_process.md
├── eStrong_Hebrew_mapping_summary.md
├── eStrong_Greek_mapping_summary.md
├── morphology_lexicon_mapping.md
└── lxx_morphology_lexicon_mapping.md
```

---

## Data Files & Schemas

### `data/morphology.tsv`
Tab-separated export of the word-level `morphology` table (**564,594** data rows: **426,581** Hebrew/Aramaic OT + **138,013** Greek NT) with **16** columns:

| Column | Description |
| --- | --- |
| `WordID` | Unique word occurrence ID |
| `ClauseID` | Clause identifier |
| `Book`, `Chapter`, `Verse` | Biblical reference |
| `Word` | Inflected surface form |
| `Lexeme` | Lemma form |
| `Gloss` | English gloss |
| `LexicalEntry` | BibleMate lexical entry IDs (e.g. `E70001,H9003,` or `G3326,`) |
| `eStrong` | Consensus Extended Strong's number(s) across mapped lexicons |
| `eStrongContextSpecific` | Context-filtered `eStrong` aligned to `LexicalEntry` (preserving `a`/`b` subdivisions and homograph splits) |
| `BDBE`, `CHALOT`, `HALOT` | Mapped Hebrew/Aramaic lexicon entry IDs |
| `BDAG`, `LSJ` | Mapped Greek lexicon entry IDs |

### `data/Morphology.lexicon`
SQLite database containing:
- `Lexicon (Topic NVARCHAR(100), Definition TEXT)` — source lexicon definitions (`E...` and `G...` topics).
- `Mapping (Topic TEXT PRIMARY KEY, eStrongContextSpecific TEXT, BDBE TEXT, CHALOT TEXT, HALOT TEXT, BDAG TEXT, LSJ TEXT)` — **14,635** mapped entries (**9,236** Hebrew/Aramaic `E...` + **5,399** Greek `G...`).

### `lexicon_mapping/*.tsv`
Each lexicon mapping file has 3 tab-separated columns (`<LEXICON>`, `eStrong`, `lexeme`) with sequential IDs (`BDBE1`–`BDBE9514`, `CHALOT1`–`CHALOT9067`, `HALOT1`–`HALOT9286`, `BDAG1`–`BDAG8256`, `LSJ1`–`LSJ140969`). Note that the `content` column was stripped from these TSVs.

---

## Mapping Methodology

1. **Strong's-Independent Headword Mapping**
   - Each `E...` (Hebrew/Aramaic) and `G...` (Greek) entry in `Morphology.lexicon` was matched directly against the headwords (`lexeme` and, where needed, entry `content`) of the five lexicons without relying on Strong's numbers.
   - **Hebrew/Aramaic** ([hebrew_lexicon_mapping_process.md](hebrew_lexicon_mapping_process.md)): headword expansion (`(...)`, `/`), Unicode `NFKC` and vowel/dagesh normalization, 4-tier exact-to-consonantal matching, multi-word compound resolution, morphological/orthographic variants, and 1-edit fuzzy/content matching.
   - **Greek** ([greek_lexicon_mapping_process.md](greek_lexicon_mapping_process.md)): headword expansion, polytonic Unicode `NFKC` normalization, 3-tier exact-to-diacritic-stripped matching, voice/nominal/comparative morphological variants, 1-edit fuzzy matching, and suppletive stem lookup.

2. **`eStrong` & `eStrongContextSpecific` Derivation**
   - `eStrong` values were mapped from `000-TBESH` and `000-TBESG` ([eStrong_Hebrew_mapping_summary.md](eStrong_Hebrew_mapping_summary.md), [eStrong_Greek_mapping_summary.md](eStrong_Greek_mapping_summary.md)), reconciled via cross-lexicon consensus on `morphology`, and audited to **100%** word-level coverage.
   - `eStrongContextSpecific` filters `eStrong` against `LexicalEntry` to disambiguate homographs and preserve TBESH `a`/`b` subdivisions, then aggregates back into `Morphology.lexicon`'s `Mapping` table ([morphology_lexicon_mapping.md](morphology_lexicon_mapping.md)).

---

## Coverage Summary

| `Morphology.lexicon` (`Mapping`) | Rows | `eStrongContextSpecific` | `BDBE` | `CHALOT` | `HALOT` | `BDAG` | `LSJ` |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Hebrew/Aramaic (`E...`) | 9,236 | 9,236 (100.00%) | 9,236 (100.00%) | 9,236 (100.00%) | 9,236 (100.00%) | — | — |
| Greek (`G...`) | 5,399 | 5,399 (100.00%) | — | — | — | 5,399 (100.00%) | 4,965 (91.96%) |

*(The 434 Greek `G...` entries without an `LSJ` mapping are primarily NT-only biblical Hebrew/Aramaic proper names and Semitic transliterations absent from classical `LSJ`.)*

---

## Full Context-Specific Audit

An independent, content-verified audit was performed across all **1,188,287** word rows in `morphology.tsv` (**564,594** rows: OT Hebrew/Aramaic + NT Greek) and `morphologyLXX.tsv` (**623,693** rows: LXX Greek). All 6 context-specific columns (`BDBEContextSpecific`, `CHALOTContextSpecific`, `HALOTContextSpecific`, `BDAGContextSpecific`, `LSJContextSpecific`, `eStrongContextSpecific`) were verified directly against the actual lexicon definitions. See [full_audits/audit_report.md](full_audits/audit_report.md) and [full_audits/valid_multi_ids.md](full_audits/valid_multi_ids.md) for full details.

| Audited File | Total Rows | Bad Columns | Cross-Testament Errors | Invalid IDs | Remaining Multi-ID Rows |
| --- | ---: | ---: | ---: | ---: | ---: |
| `full_audits/morphology.tsv` | 564,594 | 0 | 0 | 0 | OT only: `BDBE` 120, `CHALOT` 166, `HALOT` 23, `eStrong` 2,694; NT: **0** |
| `full_audits/morphologyLXX.tsv` | 623,693 | 0 | 0 | 0 | **0** across all columns |

Key categories of fixes recorded in [full_audits/changes_morphology.tsv](full_audits/changes_morphology.tsv) and [full_audits/changes_morphologyLXX.tsv](full_audits/changes_morphologyLXX.tsv):

- **OT Hebrew/Aramaic (`28,727` rows fixed):** Corrected Aramaic-only `BDBE` stubs mapped to Hebrew verses (e.g., `ראה`, `יצא`, `עלה`, `ענה`), wrong headword/homonym entries (e.g., `בֵּלֶת`, `שׂים`, `זָר`), invalid bare `eStrong` codes (`72` rows → `0`), and reduced `eStrongContextSpecific` multi-IDs from `25,747` to `2,694` rows.
- **NT Greek (`171` rows fixed):** Fixed wrong `BDAG` headwords and stubs (e.g., `ἐπαγγέλλω`, `προέπω`, `Ναθάν`, `ἐμπρήθω`, `ἐκπετάννυμι`), cleared proper-noun `LSJ` collisions, and resolved all multi-IDs (`0` remaining).
- **LXX Greek (`3,313` rows fixed):** Cleared false proper-noun-to-common-word collisions across `LSJ`, `BDAG`, and `TBESG` (e.g., `Σαούλ`, `Φαραώ`, `Συρία`, `Λίβανος`), fixed `Χαναναῖος` (`G2581` → `G5478`) and `ιν` (`LSJ61042`), and resolved all multi-IDs (`0` remaining).

### Syncing `lexicon_mapping/*.tsv` with Full Audits

The headword-level mapping files in `lexicon_mapping/` were updated from `full_audits/` (removing `(lexicon_id, eStrong)` pairs dropped in `changes_*.tsv` and no longer observed in `morphology*.tsv`, and applying verified headword-level additions/replacements while excluding compound place-name fallbacks):

| File | Total Rows | Rows Updated | `eStrong` Removed | `eStrong` Added |
| --- | ---: | ---: | ---: | ---: |
| `lexicon_mapping/BDBE.tsv` | 9,514 | 206 | 286 | 1 |
| `lexicon_mapping/CHALOT.tsv` | 9,067 | 267 | 393 | 1 |
| `lexicon_mapping/HALOT.tsv` | 9,286 | 245 | 379 | 2 |
| `lexicon_mapping/BDAG.tsv` | 8,256 | 15 | 10 | 6 |
| `lexicon_mapping/LSJ.tsv` | 140,969 | 68 | 68 | 1 |

---

## Documentation

- [hebrew_lexicon_mapping_process.md](hebrew_lexicon_mapping_process.md) — Hebrew/Aramaic (`BDBE`, `CHALOT`, `HALOT`) headword mapping pipeline
- [greek_lexicon_mapping_process.md](greek_lexicon_mapping_process.md) — Greek (`BDAG`, `LSJ`) headword mapping pipeline
- [eStrong_Hebrew_mapping_summary.md](eStrong_Hebrew_mapping_summary.md) — Hebrew `eStrong` mapping against `000-TBESH`
- [eStrong_Greek_mapping_summary.md](eStrong_Greek_mapping_summary.md) — Greek `eStrong` mapping against `000-TBESG`
- [morphology_lexicon_mapping.md](morphology_lexicon_mapping.md) — `Morphology.lexicon` `Mapping` table schema, synchronization, and coverage
- [lxx_morphology_lexicon_mapping.md](lxx_morphology_lexicon_mapping.md) — LXX Greek morphology lexicon mapping
- [full_audits/audit_report.md](full_audits/audit_report.md) — Full context-specific audit report across OT, NT, and LXX
- [full_audits/valid_multi_ids.md](full_audits/valid_multi_ids.md) — Documentation of remaining valid multi-ID mappings

---

## Reference Attribution

Extended Strong's reference lexicons (`000-TBESH` and `000-TBESG`) in `lexicon_mapping/TBESH_TBESG_downloaded_2026-11-18/` are from [STEPBible.org](https://www.stepbible.org/) and licensed under **CC BY**.

## License

<a href="https://github.com/accordbible/mapping-lexicons">AccordBible Lexicon Mapping Data</a> © 2027 by <a href="https://accordbible.org">AccordBible.org</a> is licensed under <a href="https://creativecommons.org/licenses/by-nc-sa/4.0/">Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International</a><img src="https://mirrors.creativecommons.org/presskit/icons/cc.svg" alt="" style="max-width: 1em;max-height:1em;margin-left: .2em;"><img src="https://mirrors.creativecommons.org/presskit/icons/by.svg" alt="" style="max-width: 1em;max-height:1em;margin-left: .2em;"><img src="https://mirrors.creativecommons.org/presskit/icons/nc.svg" alt="" style="max-width: 1em;max-height:1em;margin-left: .2em;"><img src="https://mirrors.creativecommons.org/presskit/icons/sa.svg" alt="" style="max-width: 1em;max-height:1em;margin-left: .2em;">
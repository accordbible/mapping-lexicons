# Full Context-Specific Lexicon Mapping Audit Report

## 1. Scope & Deliverables

An independent, content-verified audit was performed across all **1,188,287** word rows in:
- `/home/eliran/biblemate/data/morphology.sqlite` (`564,594` rows: `426,581` OT Hebrew/Aramaic + `138,013` NT Greek) — **kept read-only**
- `/home/eliran/biblemate/data/morphologyLXX.sqlite` (`623,693` rows: LXX Greek across 54 books) — **kept read-only**

All 6 context-specific columns (`BDBEContextSpecific`, `CHALOTContextSpecific`, `HALOTContextSpecific`, `BDAGContextSpecific`, `LSJContextSpecific`, `eStrongContextSpecific`) were audited directly against the actual lexicon text in `lexicons/lexicon_mapping_working/` (`BDBE_original.tsv`, `CHALOT_original.tsv`, `HALOT_original.tsv`, `BDAG_original.tsv`, `LSJ_original.tsv`, `000-TBESH`, `000-TBESG`) rather than trusting prior automated pipelines.

### Output Files in `lexicons/full_audits/`
- `morphology.tsv` (`564,594` data rows, 12 columns, canonical `rowid` order)
- `morphologyLXX.tsv` (`623,693` data rows, 12 columns, canonical `WordID` order; Hebrew columns empty)
- `changes_morphology.tsv` (row-level before/after changelog for all `28,898` modified rows in `morphology.tsv`)
- `changes_morphologyLXX.tsv` (row-level before/after changelog for all `3,313` modified rows in `morphologyLXX.tsv`)
- `valid_multi_ids.md` (documentation of all remaining valid multi-ID mappings)
- `audit_report.md` (this report)

---

## 2. Major Errors Discovered & Fixed by Reading Actual Lexicon Content

### Track A — OT Hebrew/Aramaic (`morphology.sqlite`, `Book <= 39`: `28,727` rows fixed)
1. **Aramaic-only `BDBE` stubs mapped to Hebrew verses** (`>4,000` rows):
   - `ראה` (`1,298` rows): `BDBE7887` (`[Aramaic] ראה (√ of foll.; not Aramaic; BH רָאָה see)`) → **`BDBE7889`** (`[Hebrew] רָאָה`)
   - `יצא` (`1,068` rows): `BDBE3583` (`[Aramaic] יצא v. שֵׁיצֵא`) → **`BDBE3584`** (`[Hebrew] יָצָא`)
   - `עלה` (`890` rows): `BDBE6477` (`[Aramaic] עלה`) → **`BDBE6480`** (`[Hebrew] עָלָה`)
   - `ענה` (`414` rows): `BDBE6580` (`[Aramaic] II. ענה`) → **`BDBE6582`** (`[Hebrew] I. עָנָה`)
   - Plus `שׁכב`, `אסר`, `רחק`, `ארך`, and Aramaic-verse `הוה` (`BDBE2088..2090` Hebrew-only → Aramaic entry).
   - *(Note: `BDBE` entries like `BDBE924` `בְּ`, `BDBE2226` `וְ`, and `BDBE3361` `יֹום` contain both `[Aramaic]` and `[Hebrew]` sections merged into one row and were verified as valid.)*
2. **Wrong headword / wrong homonym entries**:
   - `בֵּלֶת` (`112` rows, "except/without", `H1115`): `BDBE1154` (`בִּלְגַּי` "Bilgai") → **`BDBE1184`** (`בֵּ֫לֶת`, `S 1115`)
   - `שׂים` (`576` verb rows, "to set/place"): `BDBE8503, BDBE8506` (`II. שׂום` / `שׂוּמָה` "fate") → **`BDBE8504`** (`שׂוּם/שִׂים` verb)
   - `זָר` (`70` rows, "stranger"): `BDBE2402` (`זָר` `S 2214` "border/molding") → **`BDBE2299`** (`זוּר` `S 2114` "stranger")
   - `קֹורֵא` (`3` rows): `HALOT1836` (`[Aramaic] דּוּרָא`) → Hebrew `קֹורֵא` (`H7124`)
   - `תַּהְפֻּכֹות`: 9 noisy `BDBE` IDs → **`BDBE9226`** (`תַּהְפֻּכָה`)
   - `שׁוּלַמִּי`: 11 noisy `HALOT` IDs → **`HALOT8293`** (`שׁוּלַמִּית`)
3. **Invalid bare `eStrong` codes** (`72` rows → `0` invalid):
   - `זָר` `H2114` → **`H2114a`**, `בֵּית עֵקֶד הָרֹעִים` `H7462` → **`H7462a`**, `בֵּית עֶדֶן` `H5730` → **`H1040`**
4. **Multi-ID disambiguation**:
   - `eStrongContextSpecific` multi-IDs reduced from `25,747` rows (`765` uniq) → **`2,694` rows (`226` uniq)** using TBESH `Morph` (POS/gender/proper-noun/Aramaic), `<ref>` verse citations, gloss/translation overlap, and lexicon alignment.
   - `BDBE` multi-IDs reduced from `1,837` → **`120` rows**, `CHALOT` from `467` → **`166`**, `HALOT` from `168` → **`23`**.

### Track B — NT Greek (`morphology.sqlite`, `Book >= 40`: `171` rows fixed)
1. **Wrong `BDAG` headwords & stubs**:
   - `ἐπαγγέλλω` (`15` rows, "promise"): `BDAG793` (`ἀπαγγέλλω` "report") → **`BDAG2906`** (`ἐπαγγέλλομαι`)
   - `προέπω` (`3` rows, "foretell"): `BDAG6267` (`πρέπω` "be fitting") → **`BDAG6321`** (`προεῖπον`)
   - `Ναθάν` (`1` row, Luke 3:31): `BDAG1743` (`Δαθάν` "Dathan") → **`BDAG5156`** (`Ναθάμ`)
   - `ἐμπρήθω`: `BDAG2704` (stub) → **`BDAG2624`** (`ἐμπίμπρημι`); `ἐκπετάζω`: `BDAG2845` (stub) → **`BDAG2467`** (`ἐκπετάννυμι`)
2. **Wrong `LSJ` proper-name collisions** cleared to `""`:
   - `Σαούλ` (`9` rows, was `LSJ113718` `σαῦλος` "waddling/effeminate"), `Ἄσσος` (`2` rows, was `LSJ3607` `ἄϊσος` "unequal"), `Κανανίτης, Καναναῖος` (`2` rows, was `LSJ137124` `χᾰνᾰναῖος` "Canaanite"), `Ῥεμφάν, Ῥαιφάν` (`1` row, was `LSJ112204` `ῥᾰφᾰνηδόν` "radish"), `Πύρρος` (`1` row, was `LSJ25999` `βυρρός` "beetle").
3. **All multi-IDs resolved to single IDs (`0` remaining in NT)**:
   - `eStrong`: `λοιπόν` (`13` rows) → **`G3064`**; `Ὦ` ("Omega", Rev 1:8, 21:6, 22:13) `G5599, G5600` → **`G5598`** (`ω, Ὦμέγα`).
   - All `8` multi-ID `BDAG` (`19` rows) and all `15` multi-ID `LSJ` (`100` rows) resolved via `FormattedWord` and verified lexicon definitions (e.g., `ἄρα` → `LSJ17593`, `ἆρα` → `LSJ17594`, `φυσιόω` → `LSJ136427`, `σκάφη` → `LSJ115277`, `φαρμακεία` → `LSJ133629`).

### Track C — LXX Greek (`morphologyLXX.sqlite`: `3,313` rows fixed)
1. **Proper-noun-to-common-word collisions** (`376` LSJ / `71` BDAG / `79` TBESG patterns inspected; all false collisions cleared to `""` while preserving valid gentilics/epithets like `Χαλδαῖος`, `Χαναναῖος`, `Φοινίκη`, `Ἐκκλησιαστής`, `Ἐπιφανής`):
   - `Σαούλ` (`380` rows, was `LSJ113718` `σαῦλος` "waddling"), `Φαραώ` (`292` rows, was `LSJ133600` `φᾰράω` "plough"), `Συρία` (`143` rows, was `LSJ122907` `σῠρία` "fabric"), `Δαν` (`94` rows, was `LSJ28957/28958` `δάν`), `Λίβανος` (`81` rows, was `LSJ77076`/`G3030` "frankincense"), `Καδης` (`42` rows, was `BDAG3902`/`G7750` "pail"), `Τύρος` (`41` rows, was `LSJ128747` `τῡρός` "cheese"), `Σινᾶ` (`39` rows, was `LSJ114785` `σίνος` "lesion"), `Λεια` (`37` rows, was `BDAG4644`/`LSJ76008`/`G3006` "smooth"), `Ἡλί` (`36` rows), `Οὐρίας` (`38` rows, was "water-bird"/"rotten egg"), etc.
2. **Verified `eStrong` & lexicon fixes**:
   - `Χαναναῖος` (`87` rows): `G2581` (`Καναναῖος` Zealot) → **`G5478`** (`Χανααναῖος` Canaanite).
   - `ιν` (`17` rows, Hebrew liquid measure *hin*): `LSJ61041, LSJ61042` → **`LSJ61042`** (`ἵν`, Egyptian/Hebrew measure).
3. **All multi-IDs resolved to single IDs (`0` remaining in LXX)**:
   - All `5` multi-ID `BDAG` (`56` rows): `χάλκεος` → **`BDAG8046`**, `πυρσός` → **`BDAG6587`**, `ἥσυχος` → **`BDAG3558`**, `θαυμασμός` → `""`, `καταλέω` → `""` (fuzzy false positives).
   - All `76` multi-ID `LSJ` (`621` rows) resolved (e.g., `βασιλεία` → `LSJ23662`/`LSJ23663`, `δέκατος` → `LSJ29606`, `ἄρα` → `LSJ17593`, `θυμός` → `LSJ59535`, `μαλακία` → `LSJ79288`).

---

## 3. Final Re-Audit Verification

| File | Total Rows | Bad Columns | Cross-Testament Errors | Invalid IDs | Remaining Multi-ID Rows |
| --- | ---: | ---: | ---: | ---: | ---: |
| `morphology.tsv` | 564,594 | 0 | 0 | 0 | OT only: `BDBE` 120, `CHALOT` 166, `HALOT` 23, `eStrong` 2,694; NT: **0** |
| `morphologyLXX.tsv` | 623,693 | 0 | 0 | 0 | **0** across all columns |

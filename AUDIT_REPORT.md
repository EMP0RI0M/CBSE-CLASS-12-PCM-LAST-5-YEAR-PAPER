# CBSE Class 12 PCM Question Paper Repository — Audit Report (90-Paper Edition)
Generated: 2026-12-27 (device date)
## Deliverable location
- GitHub repository: https://github.com/EMP0RI0M/CBSE-CLASS-12-PCM-LAST-5-YEAR-PAPER
- Organized folder: `/root/projects/CBSE CLASS 12 PCM QUESTION PAPERS/`
- Original source archives (preserved locally, not uploaded): `/root/projects/gdrive_download/` (30 ZIP files, ~500 MB)
- Repository audit folder: `audit/` (`manifest.csv`, `manifest.json`, `excluded_from_90.csv`)

## Executive summary
- The repository now contains **exactly 90 PDFs**: `5 years × 3 subjects × 2 examinations × 3 sets`.
- **Main Paper:** 45 PDFs (3 sets × 3 subjects × 5 years).
- **Compartment:** 45 PDFs (3 sets × 3 subjects × 5 years).
- Each `year/exam/subject/` folder contains exactly **Set 1, Set 2 and Set 3** (the three sets the user refers to as Set A, Set B and Set C).
- The earlier 306-PDF collection contained **multiple QP-code series per Main examination** (for example `55/1`, `55/2`, …, `55/5` for 2022 Physics). Each series has its own Set 1/2/3, so those were not the same three sets. The 306 also included 29 visually-impaired/blind papers with no regular set designation.
- **216 PDFs were removed from the organized repository** to leave the requested 90: 187 papers from other QP series and 29 visually-impaired/blind papers. All remain available in the preserved source ZIP archives; the complete list is in `audit/excluded_from_90.csv`.
- **90/90 selected PDFs have unique SHA-256 hashes** — no exact duplicates remain in the 90-paper collection.

## Selection rule used
- Only regular papers with printed/verified Set 1, Set 2 or Set 3 were eligible.
- For every `year + subject + Main Paper` group with multiple QP series, **series 1** was retained (`55/1/n`, `56/1/n`, `65/1/n` for n = 1, 2, 3).
- For Compartment, each year has only one series in the supplied source, so all three sets were retained: 2022 `/6/n`, 2023 `/C/n`, 2024 `/S/n`, 2025 `/S/n`, 2026 `/7/n`.
- **Set naming:** the actual CBSE PDFs print `Set 1`, `Set 2`, `Set 3`; they do not print Set A/B/C. Files retain the verified printed set numbers (`SET_1`, `SET_2`, `SET_3`). In the user's A/B/C terminology: **Set A = Set 1, Set B = Set 2, Set C = Set 3** (also recorded as `set_alias` in `manifest.csv`).
- Each file is named `YEAR_SUBJECT_EXAMINATION_SET_n.pdf`, for example `2025_PHYSICS_MAIN_SET_1.pdf`.

## A. Year-wise inventory
| Year | Main Paper | Compartment | Total |
|---|---:|---:|---:|
| 2022 | 9 | 9 | 18 |
| 2023 | 9 | 9 | 18 |
| 2024 | 9 | 9 | 18 |
| 2025 | 9 | 9 | 18 |
| 2026 | 9 | 9 | 18 |
| **Total** | **45** | **45** | **90** |

## B. Subject-wise inventory
| Subject | 2022 | 2023 | 2024 | 2025 | 2026 | Total |
|---|---:|---:|---:|---:|---:|---:|
| Physics | 6 | 6 | 6 | 6 | 6 | 30 |
| Chemistry | 6 | 6 | 6 | 6 | 6 | 30 |
| Mathematics | 6 | 6 | 6 | 6 | 6 | 30 |
| **Total** | **18** | **18** | **18** | **18** | **18** | **90** |

## C. Examination-wise inventory
| Examination | Physics | Chemistry | Mathematics | Total |
|---|---:|---:|---:|---:|
| Main Paper | 15 | 15 | 15 | 45 |
| Compartment | 15 | 15 | 15 | 45 |
| **Total** | **30** | **30** | **30** | **90** |

## D. Set-wise inventory
| Printed set in PDF | User alias | Files |
|---|---|---:|
| Set 1 | Set A | 30 |
| Set 2 | Set B | 30 |
| Set 3 | Set C | 30 |
| **Total** | — | **90** |

Every `year/exam/subject` folder contains one file for each of the three sets (30 folders × 3 = 90). QP codes retained per folder:

| Year | Exam | Physics codes (Sets 1/2/3) | Chemistry codes (Sets 1/2/3) | Mathematics codes (Sets 1/2/3) |
|---|---|---|---|---|
| 2022 | Main Paper | 55/1/1, 55/1/2, 55/1/3 | 56/1/1, 56/1/2, 56/1/3 | 65/1/1, 65/1/2, 65/1/3 |
| 2022 | Compartment | 55/6/1, 55/6/2, 55/6/3 | 56/6/1, 56/6/2, 56/6/3 | 65/6/1, 65/6/2, 65/6/3 |
| 2023 | Main Paper | 55/1/1, 55/1/2, 55/1/3 | 56/1/1, 56/1/2, 56/1/3 | 65/1/1, 65/1/2, 65/1/3 |
| 2023 | Compartment | 55/C/1, 55/C/2, 55/C/3 | 56/C/1, 56/C/2, 56/C/3 | 65/C/1, 65/C/2, 65/C/3 |
| 2024 | Main Paper | 55/1/1, 55/1/2, 55/1/3 | 56/1/1, 56/1/2, 56/1/3 | 65/1/1, 65/1/2, 65/1/3 |
| 2024 | Compartment | 55/S/1, 55/S/2, 55/S/3 | 56/S/1, 56/S/2, 56/S/3 | 65/S/1, 65/S/2, 65/S/3 |
| 2025 | Main Paper | 55/1/1, 55/1/2, 55/1/3 | 56/1/1, 56/1/2, 56/1/3 | 65/1/1, 65/1/2, 65/1/3 |
| 2025 | Compartment | 55/S/1, 55/S/2, 55/S/3 | 56/S/1, 56/S/2, 56/S/3 | 65/S/1, 65/S/2, 65/S/3 |
| 2026 | Main Paper | 55/1/1, 55/1/2, 55/1/3 | 56/1/1, 56/1/2, 56/1/3 | 65/1/1, 65/1/2, 65/1/3 |
| 2026 | Compartment | 55/7/1, 55/7/2, 55/7/3 | 56/7/1, 56/7/2, 56/7/3 | 65/7/1, 65/7/2, 65/7/3 |

## E. Missing / unavailable papers
**Within the selected 90-paper collection: no missing sets.** Every year, subject and examination has all three sets.

Source-level gaps from the full archive audit are recorded here for transparency; none affects the selected series-1 collection:

| Year | Subject | Exam | Source gap | Impact on selected 90 |
|---|---|---|---|---|
| 2024 | Chemistry | Main Paper | `56/4/1` and `56/5/1` were corrupted in `CHEMISTRY 2024.zip` (ZIP decompression errors) | None — selected series is `56/1/1`–`56/1/3`, all present. |
| 2024 | Mathematics | Compartment | No visually-impaired/blind paper in `Mathematics 2024 compartment.zip` | None — blind papers are excluded from the 90. |
| 2025 | Physics, Chemistry, Mathematics | Main Paper | No series `/3` files (`55/3/*`, `56/3/*`, `65/3/*`) in the supplied Main ZIPs | None — selected series is series 1, not series 3. |
| Various | All | All | 187 papers from other QP series, 29 visually-impaired/blind papers | Intentionally excluded to produce 3 sets per folder; listed in `audit/excluded_from_90.csv`. |

## F. Duplicate report
- **Selected 90 PDFs: 0 duplicates** (90 unique SHA-256 hashes).
- Full-source audit found 19 exact duplicate copies, all outside the selected series and therefore not present in the 90: 16 copies inside a nested `Chemistry/Chemistry-QP.rar` in `Chemistry 2026.zip`, and 3 duplicate copies of 2024 Mathematics series `65/5`. They were collapsed to one copy in the earlier 306-file audit and are not in this 90-file repository.
- Source ZIP archives were not modified.

## G. Unverified / inferred / excluded items
### G1. Set inferred from QP code rather than an explicit printed SET label (9 of 90)
The QP code final component (1/2/3) matched the printed SET label in 81/81 readable cases; for these 9 the set follows the same validated rule.

| File | Year | Subject | Exam | Set | QP code |
|---|---|---|---|---|---|
| `2022/Compartment/Chemistry/2022_CHEMISTRY_COMPARTMENT_SET_1.pdf` | 2022 | Chemistry | Compartment | Set 1 | 56/6/1 |
| `2022/Compartment/Chemistry/2022_CHEMISTRY_COMPARTMENT_SET_2.pdf` | 2022 | Chemistry | Compartment | Set 2 | 56/6/2 |
| `2022/Compartment/Chemistry/2022_CHEMISTRY_COMPARTMENT_SET_3.pdf` | 2022 | Chemistry | Compartment | Set 3 | 56/6/3 |
| `2023/Compartment/Chemistry/2023_CHEMISTRY_COMPARTMENT_SET_1.pdf` | 2023 | Chemistry | Compartment | Set 1 | 56/C/1 |
| `2023/Compartment/Chemistry/2023_CHEMISTRY_COMPARTMENT_SET_2.pdf` | 2023 | Chemistry | Compartment | Set 2 | 56/C/2 |
| `2023/Compartment/Chemistry/2023_CHEMISTRY_COMPARTMENT_SET_3.pdf` | 2023 | Chemistry | Compartment | Set 3 | 56/C/3 |
| `2023/Main Paper/Chemistry/2023_CHEMISTRY_MAIN_SET_1.pdf` | 2023 | Chemistry | Main Paper | Set 1 | 56/1/1 |
| `2023/Main Paper/Chemistry/2023_CHEMISTRY_MAIN_SET_2.pdf` | 2023 | Chemistry | Main Paper | Set 2 | 56/1/2 |
| `2023/Main Paper/Chemistry/2023_CHEMISTRY_MAIN_SET_3.pdf` | 2023 | Chemistry | Main Paper | Set 3 | 56/1/3 |

### G2. QP code not confirmed directly from extracted text (5 of 90)
These PDFs had OCR/extraction noise around the code; the code was derived from the source filename and matched the source subject/series pattern. All 5 are flagged `code_verified_in_text=false` in `audit/manifest.csv`.

| File | QP code | Printed set | OCR used |
|---|---|---|---|
| `2022/Main Paper/Mathematics/2022_MATHEMATICS_MAIN_SET_3.pdf` | 65/1/3 | Set 3 | True |
| `2022/Main Paper/Physics/2022_PHYSICS_MAIN_SET_3.pdf` | 55/1/3 | Set 3 | True |
| `2025/Main Paper/Physics/2025_PHYSICS_MAIN_SET_1.pdf` | 55/1/1 | Set 1 | True |
| `2025/Main Paper/Physics/2025_PHYSICS_MAIN_SET_2.pdf` | 55/1/2 | Set 2 | True |
| `2025/Main Paper/Physics/2025_PHYSICS_MAIN_SET_3.pdf` | 55/1/3 | Set 3 | True |

### G3. Excluded from the 90-paper repository (216 PDFs)
| Reason | Count |
|---|---:|
| Other QP series in Main Paper (series 2, 3, 4, 5, 6, 7); only series 1 retained | 187 |
| Visually-impaired/blind papers with no regular Set 1/2/3 designation | 29 |
| **Total excluded** | **216** |

Full per-file exclusion records are in `audit/excluded_from_90.csv` (also preserved locally in `/root/projects/CBSE_AUDIT/excluded_from_90.csv`).
- Four non-PCM files found in the original source ZIPs (3 Economics, 1 Applied Mathematics) were already excluded from the PCM collection and remain outside the 90.

## Quality verification performed
- 90 PDFs present in the organized folder, exactly 3 per each of 30 `year/exam/subject` folders.
- Every selected PDF's SHA-256 matches its record in `audit/manifest.csv`; all 90 hashes are unique.
- Page counts range from 7 to 32 pages; every file was opened and its pages decompressed during the full archive audit, with PDF header/trailer present.
- Year is taken from source archive/folder name (CBSE papers do not print the exam year), cross-checked with subject code (55/56/65) and exam-code pattern.
- All 90 files are Class 12 CBSE PCM papers; no blind, Economics, Applied Mathematics, duplicate or corrupted file is included.
- Source archives remain untouched in `/root/projects/gdrive_download/`; full 306-file source audit trail remains locally under `/root/projects/CBSE_AUDIT/`.

## Naming examples
- `2025/Physics/Main Paper` → `2025_PHYSICS_MAIN_SET_1.pdf`, `..._SET_2.pdf`, `..._SET_3.pdf` (QP codes 55/1/1, 55/1/2, 55/1/3)
- `2024/Mathematics/Compartment` → `2024_MATHEMATICS_COMPARTMENT_SET_1.pdf`, `..._SET_2.pdf`, `..._SET_3.pdf` (QP codes 65/S/1, 65/S/2, 65/S/3)
- Set A/B/C in user terminology = printed Set 1/2/3 respectively.

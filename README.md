# CBSE Class 12 PCM Question Papers (2022–2026) — 90 Papers

Curated collection of **exactly 90 CBSE Class 12 Physics, Chemistry and Mathematics question papers**: the **three required sets for every subject, year and examination**.

- **5 years** (2022–2026)
- **3 subjects** (Physics, Chemistry, Mathematics)
- **2 examinations** (Main Paper, Compartment)
- **3 sets per folder** (Set 1, Set 2, Set 3)
- **Total: 5 × 3 × 2 × 3 = 90 PDFs**

## Repository structure

```text
<year>/
  Main Paper|Compartment/
    Physics|Chemistry|Mathematics/
      YEAR_SUBJECT_EXAMINATION_SET_1.pdf
      YEAR_SUBJECT_EXAMINATION_SET_2.pdf
      YEAR_SUBJECT_EXAMINATION_SET_3.pdf
```

Examples:

- `2025/Physics/Main Paper/2025_PHYSICS_MAIN_SET_1.pdf`
- `2025/Physics/Main Paper/2025_PHYSICS_MAIN_SET_2.pdf`
- `2025/Physics/Main Paper/2025_PHYSICS_MAIN_SET_3.pdf`
- `2024/Mathematics/Compartment/2024_MATHEMATICS_COMPARTMENT_SET_1.pdf`

Every `year/exam/subject` folder contains exactly **three PDFs**.

## Set A / Set B / Set C naming

The CBSE papers themselves print **Set 1, Set 2, Set 3** — they do not print Set A/B/C. The files keep the verified printed set numbers, with the requested A/B/C mapping:

| Requested name | Printed set in PDF | Filename suffix |
|---|---|---|
| Set A | Set 1 | `SET_1` |
| Set B | Set 2 | `SET_2` |
| Set C | Set 3 | `SET_3` |

## Why the earlier repository had 306 PDFs

The earlier collection included **every QP-code series** found in the source archives. For example, 2022 Physics Main had five series (`55/1`, `55/2`, `55/3`, `55/4`, `55/5`), and each series had its own Set 1, Set 2 and Set 3. It also included 29 visually-impaired/blind papers that have no regular Set 1/2/3.

To produce the requested 90:

- For **Main Paper**, one series was selected per year/subject: **series 1** (`55/1/n`, `56/1/n`, `65/1/n`).
- For **Compartment**, the supplied source has only one series per year, so all three sets were kept (`/6/n` for 2022, `/C/n` for 2023, `/S/n` for 2024 and 2025, `/7/n` for 2026).
- **187 papers from other series** and **29 visually-impaired/blind papers** were excluded from the organized folder. They remain in the preserved source ZIP archives and are listed in `audit/excluded_from_90.csv`.

## Inventory

| Year | Main Paper | Compartment | Total |
|---|---:|---:|---:|
| 2022 | 9 | 9 | 18 |
| 2023 | 9 | 9 | 18 |
| 2024 | 9 | 9 | 18 |
| 2025 | 9 | 9 | 18 |
| 2026 | 9 | 9 | 18 |
| **Total** | **45** | **45** | **90** |

- Physics: 30 · Chemistry: 30 · Mathematics: 30
- Main Paper: 45 · Compartment: 45

## Audit files

- Full report: [`AUDIT_REPORT.md`](AUDIT_REPORT.md)
- [`audit/manifest.csv`](audit/manifest.csv) / [`audit/manifest.json`](audit/manifest.json) — all 90 files with SHA-256, page count, QP code, printed set, A/B/C alias and source archive entry
- [`audit/excluded_from_90.csv`](audit/excluded_from_90.csv) — the 216 source papers not included in the 90-paper collection, with reasons

## Verification notes

- All 90 PDFs are regular papers with verified Set 1/2/3.
- 81 sets have an explicit printed SET label confirmed in the PDF; 9 have the set inferred from the QP-code component using the same validated rule (81/81 confirmed matches).
- 5 QP codes are flagged `code_verified_in_text=false` because OCR did not cleanly read the code; the code was derived from the source filename and matched the source subject/series pattern.
- 90/90 files have unique SHA-256 hashes; no duplicates are included.
- No corrupted, blind, Economics or Applied Mathematics paper is included.
- Original 30 source ZIP archives remain preserved locally and are not uploaded to GitHub.

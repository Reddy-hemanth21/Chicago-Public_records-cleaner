# Automating Data Transformation for Public Records

A Python script that cleans the City of Chicago **Micro-Market Recovery Program –
Violations and Inspections** dataset into a tidy, analysis-ready CSV using `pandas`.

The raw data from the city portal is messy: ALL-CAPS text, dates stuck together
with times, addresses split across four columns, cryptic status codes, and several
empty columns. This script fixes all of that automatically with **10 cleaning
steps**, and runs on the full ~272,000-row dataset in under a minute.

## Files

| File | What it is |
|------|------------|
| `clean_mmrp.py` | The cleaning script |
| `mmrp_clean.csv` | The cleaned output |
| `README.md` | This file |

## The Dataset

- **Source:** [Chicago Data Portal – Micro-Market Recovery Program: Violations and Inspections](https://data.cityofchicago.org/Community-Economic-Development/Micro-Market-Recovery-Program-Violations-and-Inspe/ujwc-724r)
- **Size:** ~272,000 rows × 43 columns
- **Content:** Building inspections and code violations at properties inside
  Chicago's Micro-Market Recovery Program zones — inspection outcomes, violation
  codes and comments, addresses, and map coordinates.

## What was messy, and how the script fixed it

| # | The problem in the raw data | Example | How the script fixed it |
|---|------------------------------|---------|--------------------------|
| 1 | Several columns were almost entirely empty | `Post Direction`, `Violation Additional Comments` (100% blank) | Dropped 5 empty columns |
| 2 | Column names had capitals, spaces, slashes, hyphens | `Modified Date/Time`, `Pre-Direction` | Renamed to simple lowercase names (`modified_date_time`) |
| 3 | Extra spaces around values; blanks stored as empty text | `"  ST LAWRENCE "` | Trimmed spaces; blanks marked as missing |
| 4 | Dates and times mashed into one text field | `10/25/2019 10:58:01 AM` | Converted to real dates, split into a date and a time |
| 5 | One address split across four columns | `704` / `E` / `105TH` / `PL` | Combined into one `full_address` |
| 6 | Inspection status in ALL CAPS | `FAILED`, `PASSED` | Tidied to `Failed`, `Passed`, etc. |
| 7 | Violation status mixed plain words with cryptic codes | `COMPLIED`, `PCR1129`, `PCR31765` | Mapped words to clean labels; grouped all `PCR####` codes as `Process Code` |
| 8 | ZIP codes (defensive clean) | `60628` | Kept digits only, first 5 |
| 9 | Numbers stored as text | latitude `"41.78"`, `ward` `"9"` | Converted to real numbers |
| 10 | Possible duplicate rows | — | Checked for and removed exact duplicates |

## Evidence the data was cleaned (before → after)

- **Columns:** 43 → 40 (5 empty columns removed; date/time split and `full_address` added)
- **`inspection_status`:** ALL CAPS → 5 clean categories (Failed, Closed, Passed, Cancelled, Hold)
- **`violation_status`:** 11 mixed values → 8 clean categories, with cryptic process
  codes grouped (`Process Code` covers ~16,600 rows that were spread across `PCR1129`,
  `PCR31765`, `PCR30746`, `PCR38445`)
- **Dates:** `10/25/2019 10:58:01 AM` → `2019-10-25` + `10:58:01`
- **Address:** four separate columns → one `full_address`
- **`latitude` / `ward`:** text → real numbers (`float64` / `int64`)
- **Duplicates:** checked — none found in this version of the data

## How to Run

```bash
pip install pandas
python clean_mmrp.py
```

The script downloads the raw data directly from the Chicago Data Portal, cleans it,
and saves `mmrp_clean.csv` in the same folder. You'll see progress printed:

```
Loaded raw data: (272429, 43)
Removed 0 duplicate rows
Saved clean data: (272429, 40) -> mmrp_clean.csv
```

## How it handles problems

- The data load is wrapped in `try/except`, so a download or read problem prints a
  clear message instead of crashing.
- Date and number conversions use `errors="coerce"`: anything that can't be read as a
  date or number becomes "missing" rather than stopping the whole script.

## Author
*Hemanth Reddy Kurapati*

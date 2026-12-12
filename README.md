# Pro AV Product Matching and Data Quality Pipeline

## Business question
When a vendor sends a messy list of display and signage products, how much can be matched automatically to a clean product database, how much needs human review, and what data-quality problems does the feed contain?

## Why this project
Market-intelligence teams grow and maintain product databases from incoming data. This project simulates that workflow end to end: profile a reference database, standardize it, match messy records against it, and report on quality. My background is 15+ years in audiovisual and event technology, which guided the matching rules.

## Data
- **Reference (master) data:** ENERGY STAR Certified Displays, published by the EPA (data.energystar.gov). Downloaded December 11, 2026: 3,014 rows, 44 columns (1,649 monitors, 1,365 signage displays).
- **Incoming feed:** a synthetic messy file of about 480 records built from real master models, with a hidden answer key so accuracy can be measured. It includes case changes, dropped characters, retailer wording, brand variants, missing sizes, duplicates, and products not in the master.

## Project status
- [x] Profile the master data
- [x] Clean brand names and build an alias table
- [x] Generate the messy incoming feed and answer key
- [x] Standardize and match (brand-blocked fuzzy matching with rule checks)
- [x] Tier results: auto-match, review, escalate
- [x] Load data into Snowflake and run QC SQL
- [ ] Dashboard and findings summary

## Findings so far (master data quality)
- Brand spellings: 132 raw values collapsed to 131 after trimming whitespace and case. ViewSonic appeared with and without a leading space.
- Model Number is a family code, not a unique key. For example, AOC 22E2QA and 22E2H share 22E2.
- 109 rows fall in repeated brand, name, and number groups. Five of those groups report conflicting screen sizes.
- Reported screen sizes are exact panel measurements (such as 64.5 and 74.5 for 65" and 75" class displays), so size checks use a tolerance, not exact equality.
- 41% of rows have no Additional Model Information. Where present, it lists alternate model numbers, so the master expands from 3,014 products to 10,713 alias rows.
- 536 aliases point to more than one product within a brand, so these can't be auto-matched safely.
- About 21% of rows contain wildcard model patterns (such as 27BK55YP-*). 347 of 1,317 patterns have fewer than 5 literal characters and are too loose for automatic matching.
- UPC is missing on 53% of rows, so it can't be the primary matching key.
## Results

### Matching rules: before and after

| Version | Auto-match | Review | Escalate | Auto-match precision | In-master recall |
|---|---:|---:|---:|---:|---:|
| v1: score, gap, and size rules | 411 | 68 | 1 | 96.6% | 90.2% |
| v2: adds tail-variant rule | 387 | 92 | 1 | 100.0% | 88.0% |

The v1 errors were all fake products (not in the master) whose model number differed from a real one only in the last character. A string-similarity score can't tell that apart from a typo, so v2 sends any match whose edit falls in the last two characters to human review. This trades some recall for zero wrong auto-matches.

### Outcome by record type (v2)

| Record type | Auto-match | Review | Escalate |
|---|---:|---:|---:|
| Clean | 65 | 2 | 0 |
| Lowercase | 68 | 2 | 0 |
| Hyphen to space | 71 | 4 | 1 |
| Retailer words added | 60 | 3 | 0 |
| Brand variant | 61 | 5 | 0 |
| Typo | 30 | 28 | 0 |
| Not in master | 0 | 40 | 0 |
| Duplicate records (all types) | 32 | 8 | 0 |

Duplicate detection: 32 of 32 auto-matched duplicate records were grouped with their original and no unrelated records were merged.

## Method (planned)
1. Standardize brand and model strings (uppercase, strip punctuation and spaces).
2. Block by brand so only same-brand records are compared.
3. Score candidates with RapidFuzz against the alias table.
4. Apply rules: screen size must be within a set tolerance, and ambiguous aliases or loose wildcards go to review.
5. Tier outcomes: auto-match, human review, escalate (no credible match).
6. Measure precision and recall against the answer key.

## Repository layout
- data/ (raw download, incoming feed, answer key)
- data/processed/ (alias and pattern tables)
- notebooks/ (profiling, cleaning, matching)
- sql/ (Snowflake load and QC queries)
- reports/ (findings)

## How to reproduce
1. Download the dataset CSV from the ENERGY STAR Certified Displays page and save it as data/energystar_displays_raw.csv.
2. Create a virtual environment and install pandas, rapidfuzz, and jupyter.
3. Run the notebooks in order.

## Limitations
- The incoming feed is synthetic. Real vendor feeds will have messier, less predictable errors.
- The master covers ENERGY STAR certified products only, not the whole market. It contains no projectors.
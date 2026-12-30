# Clean Transaction Records — Retail Profitability Project

**Organization:** Swynex Technologies (Curriculum V2 / Task 01 — Data Analyst Internship)  
**Data Notice:** All inputs and synthetic test fixtures in this project are fictional practice data. No credentials, API keys, or real customer/personal records are included.

## 1. Project Structure

```text
swynex_task01_project/
├── README.md
├── clean_transactions.py              # Reproducible cleaning pipeline (stdlib only)
├── run_validation.py                  # Automated validation suite (T01–T05)
├── data/
│   ├── raw/
│   │   ├── retail-sales-raw.csv       # Supplied raw input (unchanged, 525 rows, 8 fields)
│   │   └── data-dictionary.xlsx       # Supplied field definitions
│   └── output/
│       ├── retail-sales-clean.csv     # Accepted clean records (483 rows, 11 fields)
│       ├── retail-sales-quarantined.csv # Quarantined records with reasons (17 rows)
│       ├── quality-log.csv            # Row-level audit log (50 actions)
│       ├── reconciliation-summary.json # Exact counts & financial totals
│       └── validation-results.csv     # Observed results for T01–T05
└── tests/
    ├── validation-template.csv        # Original validation template
    └── synthetic_inputs/              # Clearly labeled synthetic edge-case CSVs
```

## 2. Inputs & Assumptions

- **Supplied input:** `data/raw/retail-sales-raw.csv` (525 transaction rows, 8 fields: `order_id`, `date`, `region`, `category`, `quantity`, `unit_price`, `unit_cost`, `returned`), preserved unmodified.
- **Additional synthetic inputs:** Four small CSVs under `tests/synthetic_inputs/` (`synthetic_empty_header_only.csv`, `synthetic_constraint_violations.csv`, `synthetic_duplicates_vs_distinct.csv`, `synthetic_returned_orders.csv`) used exclusively for validation tests T02–T05.
- **Key assumptions:**
  - `order_id` is preserved as text (never coerced to a number).
  - Exact duplicates across all 8 raw fields are dropped while retaining the first occurrence; distinct `order_id`s with identical amounts are never dropped.
  - `date` must strictly match `YYYY-MM-DD`. Unparseable values (such as `invalid-date`) or impossible calendar dates (such as `2026-02-30`) are quarantined.
  - `unit_price` must be present and strictly positive (`> 0`). `unit_cost` must be present and non-negative (`>= 0`). `quantity` must be a positive integer (`> 0`). `returned` must be `0` or `1`.
  - Returned orders (`returned = 1`) remain in `retail-sales-clean.csv` for audit completeness, with recognized `line_revenue`, `line_cost`, and `line_profit` set to `0.00`.

## 3. Original-to-Output Workflow

1. **Ingest & Schema Check (`clean_transactions.py`):** Verifies the file exists, contains data rows, and includes all 8 required columns.
2. **Exact Deduplication:** Identifies exact 8-column duplicates, retains the first occurrence, drops subsequent copies, and logs each removal in `quality-log.csv` (`DROP_EXACT_DUPLICATE`). Also flags any conflicting rows sharing an `order_id` with differing values (`FLAG_CONFLICTING_ORDER_ID`).
3. **Strict Validation & Quarantine:** Validates `date`, `quantity`, `unit_price`, `unit_cost`, and `returned`. Failing rows are moved to `data/output/retail-sales-quarantined.csv` and logged in `quality-log.csv` (`QUARANTINE`).
4. **Normalization:** Trims leading/trailing whitespace and converts `category` labels to Title Case (e.g., `'home '` → `'Home'`), logging accepted changes (`NORMALIZE_CATEGORY`).
5. **Financial Calculation:** Computes `line_revenue = quantity × unit_price`, `line_cost = quantity × unit_cost`, and `line_profit = line_revenue - line_cost` for valid non-returned records (`returned = 0`).
6. **Reconciliation:** Confirms `raw_rows == accepted_rows + exact_duplicates_removed + quarantined_rows` and exports `reconciliation-summary.json`.

## 4. Row Reconciliation & Financial Summary

| Stage / Metric | Count / Value |
| --- | ---: |
| Raw input rows (`retail-sales-raw.csv`) | 525 |
| Exact duplicates removed (first copy kept) | 25 |
| Conflicting `order_id` duplicates | 0 |
| Deduplicated rows | 500 |
| Quarantined rows — invalid date only | 9 |
| Quarantined rows — missing `unit_price` only | 7 |
| Quarantined rows — both invalid date & missing `unit_price` (`ORD-0086`) | 1 |
| Total quarantined rows | 17 |
| Accepted clean rows (`retail-sales-clean.csv`) | 483 |
| — Non-returned (`returned = 0`) | 444 |
| — Returned (`returned = 1`) | 39 |
| Category label normalizations logged (accepted rows) | 8 |
| Reconciliation check (`483 + 25 + 17 == 525`) | `true` |

*Note: 9 raw rows had whitespace/lowercase category labels; 1 (`ORD-0003`) was an exact duplicate and dropped prior to normalization, leaving 8 unique accepted normalizations.*

### Non-Returned Financial Totals (444 rows)

| Category | Recognized Revenue | Total Cost | Gross Profit |
| --- | ---: | ---: | ---: |
| Accessories | 155,730.00 | 102,278.34 | 53,451.66 |
| Electronics | 180,580.00 | 116,440.01 | 64,139.99 |
| Home | 190,450.00 | 121,843.82 | 68,606.18 |
| Office | 172,420.00 | 113,954.95 | 58,465.05 |
| **Total** | **699,180.00** | **454,517.12** | **244,662.88** |

## 5. Validation Results (`data/output/validation-results.csv`)

| Test ID | Test Case | Status | Observed Summary |
| --- | --- | --- | --- |
| T01 | Normal input (`retail-sales-raw.csv`) | PASS | 525 raw → 25 duplicates removed, 17 quarantined, 483 accepted, reconciled=True |
| T02 | Missing or empty input (synthetic) | PASS | Empty header-only CSV raised `ValueError`; missing file raised `FileNotFoundError` |
| T03 | Constraint violation (synthetic bad date, missing/negative price) | PASS | 4 raw → 3 quarantined (`invalid_date`, `missing_unit_price`, `invalid_unit_price_non_positive`), 1 accepted |
| T04 | Exact duplicate vs distinct same-amount orders (synthetic) | PASS | 3 raw → 1 exact duplicate removed, 2 accepted, revenue=`1000.00` |
| T05 | Returned order revenue handling (synthetic) | PASS | 2 accepted (1 non-returned, 1 returned); revenue=`300.00`, profit=`120.00` |

## 6. Setup & Reproduction

Requires **Python 3.10+** with standard library modules only (no external packages needed).

```bash
# Run the cleaning pipeline
python3 clean_transactions.py --input data/raw/retail-sales-raw.csv --output-dir data/output

# Run the automated validation suite (regenerates validation-results.csv)
python3 run_validation.py
```

## 7. Limitations

- **No imputation:** Rows with missing `unit_price` or invalid `date` are quarantined rather than imputed to avoid distorting profitability metrics.
- **No currency specification:** The supplied data dictionary does not assign a currency unit to `unit_price` or `unit_cost`, so monetary columns are formatted to two decimal places without a currency symbol.
- **Fictional scope:** Figures represent a simulated practice dataset and should not be interpreted as real financial results.

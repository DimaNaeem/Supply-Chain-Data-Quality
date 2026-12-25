# Supply Chain Data Quality and Delivery Analysis

**Status:** data quality testing complete; delivery analysis in progress.

## Data
[DataCo Smart Supply Chain (Kaggle)](https://www.kaggle.com/datasets/shashwatwork/dataco-smart-supply-chain-for-big-data-analysis): 180,519 rows. The raw file is not included.

## Tools
Python (pandas), SQL (SQLite), Google Colab

## Profiling results
- No fully repeated rows or repeated item IDs
- Product Description is 100% blank; Order Zipcode is 86.2% blank
- No rows shipped before the order date, and no zero or negative quantity or sales
- Exception: 7,754 cancelled rows still have shipping days
- Late delivery" status matched the shipping days for all rows that were not cancelled

## Cleaning test
The original data passed the rule checks, so **I added errors to a copy for testing**.

| Error added | Rows | Fix |
|---|---|---|
| Duplicate rows | 100 | Removed |
| Untidy shipping mode text | 100 | Standardized |
| Missing shipping mode | 100 | Filled from scheduled days |
| Negative quantity | 100 | Corrected after checking against sales |

## Validation
Five SQL tests passed: row count, duplicate IDs, shipping mode values, quantity, and a comparison with the original (shipping mode and quantity).

## Issue found during loading
Only 118,795 rows loaded at first. Uploading the file again gave all 180,519.

All non-cancelled First Class rows show 2 actual days against 1 scheduled day. Possible causes: unrealistic delivery promise, date recording rule, or generated data. Needs business confirmation. Status: Open.

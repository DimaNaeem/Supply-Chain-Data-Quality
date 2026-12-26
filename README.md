# Supply Chain Data Quality and Delivery Analysis

**Status:** first version complete.

## Data
[DataCo Smart Supply Chain (Kaggle)](https://www.kaggle.com/datasets/shashwatwork/dataco-smart-supply-chain-for-big-data-analysis): 180,519 rows. The raw file is not included.

## Tools
Python (pandas), SQL (SQLite), Google Colab, PowerBI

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

## Delivery analysis
![Delivery dashboard](dashboard.png)

Excludes cancelled shipments. Rows are order items.

- Overall late rate: **57.3%**
- By shipping mode: First Class 100%, Second Class 79.8%, Same Day 47.9%, Standard Class 39.8%
- Regions range from 51.6% to 60.1%. A chi-square test found a statistically significant but very weak link (Cramér's V = 0.021)

**Exception:** every First Class row took 2 days against a 1-day promise. This needs business confirmation (target, recording method, or generated data).

**Recommendation:** review delivery targets by shipping mode, starting with First Class.

**Limitations:** public dataset with unusually even delivery days; the analysis does not prove the cause of delays.

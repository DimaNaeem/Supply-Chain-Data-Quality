# Data Quality Rules

These are practice rules I wrote for a public dataset.

## Quality rules

| ID | Type | Rule | Why it matters | Original data | SQL test on cleaned copy |
|---|---|---|---|---|---|
| DQ1 | Uniqueness | Each Order Item Id appears once | Duplicates inflate counts and sales | Pass | TC02 |
| DQ2 | Validity | Shipping date is not before order date | Goods cannot ship before they are ordered | Pass |
| DQ3 | Validity | Quantity is above zero | An order item needs a real quantity | Pass | TC04 |
| DQ4 | Validity | Sales are above zero | Wrong sales distort reports | Pass | Not tested |
| DQ5 | Consistency | "Late delivery" status matches actual days above scheduled days (not cancelled) | The late rate depends on it | Pass | Not tested |
| DQ6 | Completeness and validity | Shipping Mode is First Class, Second Class, Same Day or Standard Class | Needed to compare shipping modes | Not tested separately | TC03 |

## Cleaning rules

| ID | Problem | Action |
|---|---|---|
| CR1 | Fully repeated rows | Keep one |
| CR2 | Extra spaces or capitals in Shipping Mode | Standardize the spelling |
| CR3 | Missing Shipping Mode | Fill from scheduled days, only when each value has one mode |
| CR4 | Negative quantity | Make positive only when quantity x product price matches sales; otherwise flag it |

## Acceptance criteria for the cleaned copy

- Row count matches the original (TC01)
- TC02, TC03 and TC04 return zero problems
- Shipping Mode and quantity match the original (TC05)

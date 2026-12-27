# Defect and Exception Log

## Defects

| ID | Problem | Rows affected | Cause | Fix | How checked | Status |
|---|---|---|---|---|---|---|
| DQ-001 | Only 118,795 of 180,519 rows loaded | 61,724 missing | Likely incomplete upload to Colab | Uploaded the file again | Row count was 180,519 | Closed |
| DQ-002 | Duplicate rows (added for testing) | 100 | Test error | Removed | TC01, TC02 | Closed |
| DQ-003 | Untidy Shipping Mode text (added for testing) | 100 | Test error | Standardized spelling | TC03, TC05 | Closed |
| DQ-004 | Missing Shipping Mode (added for testing) | 100 | Test error | Filled from scheduled days | TC03, TC05 | Closed |
| DQ-005 | Negative quantity (added for testing) | 100 | Test error | Made positive after checking against sales | TC04, TC05 | Closed |

## Exceptions (need business confirmation)

| ID | Observation | Rows affected | Question for the business | Handling in this project | Status |
|---|---|---|---|---|---|
| EX-001 | Cancelled rows still have actual shipping days | 7,754 | Why does a cancelled order have shipping days? | Left out of delivery analysis | Open |
| EX-002 | Every non-cancelled First Class row took 2 days against 1 scheduled | 26,513 | Is the target wrong, or how are dates recorded? | Kept and reported as a finding | Open |

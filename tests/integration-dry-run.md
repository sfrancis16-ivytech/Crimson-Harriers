# Integration Dry Run, November 21, 2026

**Tester:** Steven Francis (testing lead) · **Result:** Pass, 0 differences

**Replaced by the final run on Dec 16, 2026 (see [test-log.md](test-log.md)).** Kept as history.

**This is a dry run.** Modules 1 to 4 were run from staged drafts written by Steven so the whole program could be tested end to end. The official integration test is repeated with the final drafts of Modules 1 to 4 once they are in the repository.

## What was run

| Module | Version used |
|---|---|
| 0. Main program | Draft 2 (Nov 21) |
| 1. Employee information | Staged draft for Shenease to review |
| 2. Rate lookup | Staged draft, with the pay rates table (10 IDs) |
| 3. Gross pay | Backup draft |
| 4. Taxes and net pay | Backup draft |
| 5. Record results | Draft 1 (Oct 3) |

## How it was checked

The pseudocode of all six modules was translated line by line into a short script, which plays the part of the computer in a desk check: it follows each statement in order and types the clerk's entries below. Its spreadsheet was then compared cell by cell with [`data/payroll-results-sample.csv`](../data/payroll-results-sample.csv). The script is a testing aid only and is not part of the submission.

**Clerk's entries:** access code `PAY2026`, menu `1`, then for each employee:

| # | First, last, ID, dependents | Hours entered | Extra entry |
|---|---|---|---|
| 1 | Ana, Lopez, 1001, 2 | 40 | |
| 2 | Ben, Carter, 1002, 0 | 32 | |
| 3 | Cara, Nguyen, 1003, 1 | 45 | |
| 4 | Dev, Patel, 1004, 3 | 40.5 | |
| 5 | Eli, Brooks, 1005, 0 | 60 | |
| 6 | Fay, Kim, 1006, 1 | 0 | |
| 7 | Gus, Reed, 1007, 4 | 80 | `Y` to confirm the unusual hours |
| 8 | Hana, Ortiz, 1008, 2 | −5, then 38 | |
| 9 | Ivan, Shaw, 9999, 0 | 40 | |
| 10 | Jo, Diaz, 1010, 1 | "forty", then 40 | |

Then menu `2` (summary again) and `3` (exit).

## Results

| # | Expected status | Actual status | Gross | State | Federal | Net | Pass/Fail |
|---|---|---|---|---|---|---|---|
| 1 | OK | OK | $720.00 | $40.32 | $56.88 | $622.80 | Pass |
| 2 | OK | OK | $672.00 | $37.63 | $53.09 | $581.28 | Pass |
| 3 | OK | OK | $950.00 | $53.20 | $75.05 | $821.75 | Pass |
| 4 | OK | OK | $1,018.75 | $57.05 | $80.48 | $881.22 | Pass |
| 5 | OK | OK | $1,120.00 | $62.72 | $88.48 | $968.80 | Pass |
| 6 | OK | OK | $0.00 | $0.00 | $0.00 | $0.00 | Pass |
| 7 | FLAGGED | FLAGGED | $2,200.00 | $123.20 | $173.80 | $1,903.00 | Pass |
| 8 | OK | OK, −5 rejected | $741.00 | $41.50 | $58.54 | $640.96 | Pass |
| 9 | SKIPPED | SKIPPED, "9999 is not on file" | $0.00 | $0.00 | $0.00 | $0.00 | Pass |
| 10 | OK | OK, "forty" rejected | $690.00 | $38.64 | $54.51 | $596.85 | Pass |

**Summary shown after the run, and again from menu choice 2:** 9 paid (1 flagged), 1 skipped, 0 errors. Total gross $8,111.75, state $454.26, federal $640.83, net $7,016.66. This matches the expected summary in the test log exactly.

**Every row adds up:** gross − state − federal = net, to the cent, on all 10 rows and on the totals row.

## Unit scenarios checked in the same session

45 scenarios with exact expected values were also checked, all passing:

- Module 0: M0-1 to M0-4 (access code) and M0-11 (running payroll twice does not double the totals)
- Module 1: M1-1 to M1-15
- Module 2: M2-1 to M2-6
- Module 3: M3-1 to M3-9, including the rounding case M3-9
- Module 4: M4-1 to M4-7 and M4-9
- Module 5: M5-9 (totals of three rows)
- The pay rates table has no repeated employee ID, so the primary key holds

Scenarios that depend on screen wording or a test record not in the table (M2-7 to M2-9, the rest of Modules 0 and 5) are still to be desk-checked by the assigned tester.

## What this proves, and what it does not

It proves the modules fit together: the shared names match, every module sets what the next one needs, and the security checks give the statuses we planned. It does not replace each owner's own draft or the tester's sign-off in each module's table.

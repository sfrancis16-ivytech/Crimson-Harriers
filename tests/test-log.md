# Test Log

**Testing lead:** Steven Francis (no one else volunteered, so the role defaulted to the leader as planned) · **Started:** October 17, 2026 · **Updated:** December 20, 2026

This log holds every test for the payroll program, the result we expect, and the result we actually got.

## How we test pseudocode

Pseudocode can't be run on a computer, so each test is a **desk check**. The tester walks through the pseudocode by hand with the test input, writes down what each variable holds, and compares the final output with the expected result. A test passes when every value matches to the cent and the status (OK, FLAGGED, SKIPPED or ERROR) matches.

The final run was done with a small trace script that reads the pseudocode straight out of the files in `modules/` and follows each statement in order. The script holds no payroll rules of its own, so the results come from the pseudocode and nothing else. It also stops if a name was never declared, a constant is changed, or a value has the wrong type.

Two rules from our instructor's check-in feedback (Oct 11) are built into the expected results:

- **Dependents are only recorded.** They are saved in the spreadsheet but do not change any tax.
- **Unusual hours are confirmed and flagged, not rejected.** Hours above 60 are paid once the clerk confirms them, and the row is marked FLAGGED for review.

## 1. Integration test: full run of 10 employees

The input for each employee is in the table below. The expected spreadsheet is [`../data/payroll-results-sample.csv`](../data/payroll-results-sample.csv). The employees are made up, and the expected results were calculated in advance from the project's pay and tax rules.

Taxes are 5.6% (state) and 7.9% (federal) of gross pay, each rounded to the cent. Net pay = gross − state − federal.

| # | Scenario | Input | Expected status | Gross | State | Federal | Net | Actual | Pass/Fail |
|---|---|---|---|---|---|---|---|---|---|
| 1 | Standard week | 1001, 40 hrs, $18.00 | OK | $720.00 | $40.32 | $56.88 | $622.80 | OK, gross $720.00, net $622.80 | Pass |
| 2 | Part time | 1002, 32 hrs, $21.00 | OK | $672.00 | $37.63 | $53.09 | $581.28 | OK, gross $672.00, net $581.28 | Pass |
| 3 | Overtime | 1003, 45 hrs, $20.00 | OK | $950.00 | $53.20 | $75.05 | $821.75 | OK, gross $950.00, net $821.75 | Pass |
| 4 | Just past 40 hours | 1004, 40.5 hrs, $25.00 | OK | $1,018.75 | $57.05 | $80.48 | $881.22 | OK, gross $1,018.75, net $881.22 | Pass |
| 5 | Heavy overtime, at the 60-hour limit | 1005, 60 hrs, $16.00 | OK | $1,120.00 | $62.72 | $88.48 | $968.80 | OK, gross $1,120.00, net $968.80 | Pass |
| 6 | Zero hours | 1006, 0 hrs, $30.00 | OK | $0.00 | $0.00 | $0.00 | $0.00 | OK, gross $0.00, net $0.00 | Pass |
| 7 | Unusual hours, confirmed | 1007, 80 hrs, $22.00 | FLAGGED | $2,200.00 | $123.20 | $173.80 | $1,903.00 | FLAGGED, gross $2,200.00, net $1,903.00 | Pass |
| 8 | Negative hours | 1008, -5 (rejected), then 38 hrs, $19.50 | OK | $741.00 | $41.50 | $58.54 | $640.96 | OK, gross $741.00, net $640.96 | Pass |
| 9 | ID not in the rate table | 9999, 40 hrs | SKIPPED | $0.00 | $0.00 | $0.00 | $0.00 | SKIPPED, gross $0.00, net $0.00 | Pass |
| 10 | Letters in the hours field | 1010, "forty" (rejected), then 40 hrs, $17.25 | OK | $690.00 | $38.64 | $54.51 | $596.85 | OK, gross $690.00, net $596.85 | Pass |

**Expected summary after the run:** 9 employees paid (1 of them flagged), 1 skipped, 0 errors. Total gross $8,111.75, state tax $454.26, federal tax $640.83, net pay $7,016.66.

**Actual summary (Dec 20):** 9 paid (1 flagged), 1 skipped, 0 errors. Total gross $8,111.75, state $454.26, federal $640.83, net $7,016.66. Every cell of the results spreadsheet matched the expected file.

## 2. Unit tests: each module on its own

Each module file ends with its own table of test scenarios. The plan was for each module to be checked by someone other than its author. Shenease checked Module 2 by hand with four employee IDs. She also took on a hand check of Modules 3 and 4 at the Dec 16 call, which has not come in as of Dec 20.

| Module | Scenarios | Written by | Trace run (Dec 20) | Second person check |
|---|---|---|---|---|
| [Module 0: Main program](../modules/module-0-main.md) | 11 (M0-1 to M0-11) | Steven | 11 of 11 pass | Shenease, open |
| [Module 1: Employee information](../modules/module-1-employee-info.md) | 17 (M1-1 to M1-17) | Steven | 17 of 17 pass | Shenease, open |
| [Module 2: Rate lookup](../modules/module-2-rate-lookup.md) | 11 (M2-1 to M2-11) | Shenease | 11 of 11 pass | Trace run by Steven |
| [Module 3: Gross pay](../modules/module-3-gross-pay.md) | 9 (M3-1 to M3-9) | Steven | 9 of 9 pass | Shenease, not received |
| [Module 4: Taxes and net pay](../modules/module-4-taxes-net-pay.md) | 9 (M4-1 to M4-9) | Steven | 9 of 9 pass | Shenease, not received |
| [Module 5: Record results](../modules/module-5-record-results.md) | 11 (M5-1 to M5-11) | Steven | 11 of 11 pass | Shenease, open |

## 3. Security tests

These tests prove the security checks work. Each one is also listed in a table above.

| Check | Tests |
|---|---|
| Access code, 3 tries | M0-1, M0-2, M0-3, M0-4 |
| Menu choice must be 1, 2 or 3 | M0-5 |
| Bad hours rejected (negative, letters, more than a week) | Integration 8, 10, M1-9, M1-10, M1-15 |
| Names not blank, ID exactly 4 digits, dependents a whole number | M1-2 to M1-8, M1-16 |
| Unusual hours confirmed and flagged | Integration 7, M1-11, M1-12, M1-17 |
| Employee ID must be on file, with a rate above zero | Integration 9, M0-9, M2-5, M2-7, M2-10 |
| Employee ID must be in the table only once | M2-11 |
| Pay amounts sanity-checked before saving | M5-6, M5-7 |
| No values carry over between employees | M0-10 |

## 4. Run log

Add one row each time a test is run. Newest at the top.

| Date | Test(s) | Tester | Result | Notes |
|---|---|---|---|---|
| Dec 20 | Integration 1 to 10, all 68 unit scenarios | Trace script, for the testing lead | Pass, 0 differences | Shenease's Module 2 is in. M2-11 (duplicate ID) was added. The 12 planted bugs were run again and all 12 were caught |
| Dec 20 | Module 2, IDs 1001, 9999, 1002 (in the table twice) and 1003 (rate of 0) | Shenease, by hand | Match | 1001 gets $18.00. The other three are skipped with a rate of $0.00 |
| Dec 19 | Integration 1 to 10, all 67 unit scenarios | Trace script, for the testing lead | Pass, 0 differences | Re-run before the files went up on GitHub. No changes since Dec 16. Will run again when Shenease's Module 2 comes in |
| Dec 16 | Integration 1 to 10, all 67 unit scenarios | Trace script, for the testing lead | Pass, 0 differences | Final files in `modules/`. The logic was also broken on purpose in 12 places (overtime rate, 40-hour limit, tax base, hour limits, blank names, ID check, negative rate, login tries, carry-over, sanity check, totals reset) and the tests caught all 12. A follow-up check the same day found that names of only spaces were accepted. Module 1 was fixed with `trim()` and three scenarios were added |
| Nov 21 | Integration 1 to 10 (dry run), M0-1 to M0-4, M0-11, M1, M2, M3, M4, M5-9 | Script, for the testing lead | Pass, 0 differences | Dry run with the staged drafts of Modules 1 to 4, not the final ones. Checked with a line-by-line translation of the pseudocode. Details in [integration-dry-run.md](integration-dry-run.md) |

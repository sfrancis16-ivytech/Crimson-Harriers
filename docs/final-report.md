# Payroll Program: Final Report

**Team:** Crimson Harriers (Red Group 1) · **Leader:** Steven Francis · **Course:** SDEV120 Computing Logic, Ivy Tech, Fall 2026 · **Due:** Sunday, December 20, 2026, 11:59 PM

The full report is the Word document submitted in IvyLearn. This page points to the same evidence in the repository. The whole program in one file is [full-program-pseudocode.txt](full-program-pseudocode.txt), and the results and test tables are in [payroll-results-and-tests.xlsx](../data/payroll-results-and-tests.xlsx).

## Requirements

| Requirement | Where it is met | Proof |
|---|---|---|
| First name, last name, ID, dependents and hours | Module 1, `getEmployeeInfo()` | M1-1 to M1-17 |
| Hourly rate from a database, employee ID as the primary key | Module 2, `getHourlyRate()`, and `data/pay-rates.csv` | M2-1 to M2-10, case 9 |
| Gross pay up to 40 hours, overtime at 1.5 times the rate | Module 3, `calculateGrossPay()` | M3-1 to M3-9, cases 3, 4, 5 and 7 |
| State tax 5.6% and federal tax 7.9%, both on the pre-tax amount | Module 4, `calculateTaxes()` | M4-1 to M4-9 |
| Pre-tax and post-tax amounts | `grossPay` and `netPay` | Every row of the results |
| Results in a spreadsheet | Module 5, `PayrollResults.csv` | M5-1 to M5-11 |
| Variables defined | `system-design.md` section 5, declared in Module 0 | Module 0 |
| At least 3 modules | Six modules | Hierarchy chart |
| Proof of security checks | Test log, section 3 | All pass |
| At least 10 test cases with results | Test log, sections 1 and 2 | 10 of 10 and 67 of 67 pass |
| Every member writes some of the pseudocode | See below | In progress (Shenease, Module 2) |

## Results

9 paid (1 flagged), 1 skipped, 0 errors. Gross $8,111.75, state tax $454.26, federal tax $640.83, net $7,016.66. Every value matched the expected results.

## Contributions

| Member | Contributed |
|---|---|
| Steven Francis | System design, Modules 0, 3, 4 and 5, the current versions of Modules 1 and 2, test data, test runs, project plan, check-ins and this report |
| Shenease Guy | Assigned Modules 1 and 2. At the December 16 call she took Module 2 (her own version) and a hand check of Modules 3 and 4. In progress as of December 19 |
| Andrea Wilson | Assigned Modules 3 and 4. No work received |

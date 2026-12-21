# Crimson Harriers: Payroll Program

**SDEV120 Computing Logic** · Ivy Tech Community College · Fall 2026<br>
**Team:** Crimson Harriers (Red Group 1) · **Leader and testing lead:** Steven Francis

This is our group term project: a payroll "program" for 10 employees, written in **pseudocode** in the style of our textbook (*Programming Logic and Design*). Nothing in here is real code that runs. The point of the project was structure, so the program is split into six modules that each do one job and fit together through a shared variable list.

![Hierarchy chart of the payroll program](docs/hierarchy-chart.png)

## Where things stand (Dec 20, 2026)

| | |
|---|---|
| Modules written | 6 of 6 |
| Full 10 employee run | 10 of 10 cases pass |
| Module test scenarios | 68 of 68 pass |
| Run totals | Gross $8,111.75 · State tax $454.26 · Federal tax $640.83 · Net $7,016.66 |
| Final submission | Sun, Dec 20, 11:59 PM (IvyLearn) |

## What the program does

1. The payroll clerk signs in with an access code (3 tries).
2. A menu comes up: 1 Run payroll, 2 View summary, 3 Exit.
3. For each of the 10 employees, the program:
   1. takes the name, employee ID, dependents and hours worked, and checks every entry
   2. looks up the hourly rate in the pay rates table, using the employee ID as the primary key
   3. works out gross pay (regular pay up to 40 hours, overtime at 1.5 times the rate past that)
   4. takes out state tax (5.6%) and federal tax (7.9%), both on the pre-tax amount, to get net pay
   5. saves a row to the results spreadsheet
4. A summary shows the counts and totals.

Every employee ends up with a status of **OK**, **FLAGGED** (unusual hours, confirmed by the clerk and still paid), **SKIPPED** (bad entry, ID not on file or in the table twice, or a bad rate) or **ERROR** (the amounts failed a last sanity check). The status is saved on the row, so the spreadsheet itself shows what each check did.

## Team

| Member | Role | Work |
|---|---|---|
| Steven Francis | Group leader, testing lead | System design and hierarchy chart, Modules 0, 1, 3, 4 and 5, test data, test runs, project plan, check-ins and this repository |
| Shenease Guy | Team member | Wrote Module 2, including the rule to skip duplicate IDs, and checked it by hand with four employee IDs |
| Andrea Wilson | Team member | Originally assigned Modules 3 and 4. No work received, so I wrote them |

## Files

### `modules/`: the pseudocode

| Module | File | What it does | Written by |
|---|---|---|---|
| 0 | [module-0-main.md](modules/module-0-main.md) | Access code, menu, the 10 employee loop, calls everything else in order | Steven |
| 1 | [module-1-employee-info.md](modules/module-1-employee-info.md) | Name, ID, dependents and hours, each with its own checks and 3 tries | Steven |
| 2 | [module-2-rate-lookup.md](modules/module-2-rate-lookup.md) | Finds the hourly rate in the pay rates table by employee ID, and skips an ID that is missing or in the table twice | Shenease |
| 3 | [module-3-gross-pay.md](modules/module-3-gross-pay.md) | Regular pay and overtime | Steven |
| 4 | [module-4-taxes-net-pay.md](modules/module-4-taxes-net-pay.md) | State tax, federal tax, net pay | Steven |
| 5 | [module-5-record-results.md](modules/module-5-record-results.md) | Sanity check, spreadsheet rows, totals and the summary | Steven |

The whole program in one plain text file is [docs/full-program-pseudocode.txt](docs/full-program-pseudocode.txt).

### `docs/`: design and plan

| File | What it is |
|---|---|
| [system-design.md](docs/system-design.md) | **Start here.** The shared variable list and what each module has to use and set |
| [project-plan.md](docs/project-plan.md) | Development plan: owners, schedule, security approach and testing |
| [final-report.md](docs/final-report.md) | Short version of the final report: requirements, results and who did what |
| [hierarchy-chart.png](docs/hierarchy-chart.png) / [.pdf](docs/hierarchy-chart.pdf) | Chart of every module and the order they run in |

### `tests/`: proof that it works

| File | What it is |
|---|---|
| [test-log.md](tests/test-log.md) | Every test with its expected and actual result, the security test map and the run log |
| [integration-dry-run.md](tests/integration-dry-run.md) | The first full run from Nov 21 (kept as history, replaced by the final runs) |

### `data/`: the database and the results

| File | What it is |
|---|---|
| [pay-rates.csv](data/pay-rates.csv) | The pay rates table. Employee ID is the primary key |
| [payroll-results-sample.csv](data/payroll-results-sample.csv) | Expected results for the 10 test employees, worked out ahead of time |
| [payroll-results-and-tests.xlsx](data/payroll-results-and-tests.xlsx) | Results workbook: payroll results, pay rates, a formula check, the 10 test cases and every module test |

### `check-ins/`: meetings and submissions

| File | What it is |
|---|---|
| [meeting-log.md](check-ins/meeting-log.md) | Meetings, decisions and team activity, newest first |
| [module-3-check-in.md](check-ins/module-3-check-in.md) | Our first check-in and the instructor's answers |
| [module-6-check-in.md](check-ins/module-6-check-in.md) | Check-In #3 (Module 6) |

## How we tested it

Pseudocode doesn't run on a computer, so every test is a **desk check**: follow the statements in order, keep track of each variable, and compare the outcome with an answer worked out ahead of time. For the final runs I used a small trace script that reads the pseudocode straight out of `modules/` and does the following along for me (it holds no payroll rules of its own, so the results come from the pseudocode and nothing else).

- **10 made up employees,** four of them meant to cause trouble: 80 hours (confirmed and flagged), negative hours, the word "forty" in the hours field, and an ID that isn't on file. Every value matched the expected spreadsheet to the cent.
- **68 module scenarios,** with expected and actual results in the table at the bottom of each module file.
- **12 planted bugs** (overtime at the regular rate, taxes on the wrong amount, negative hours let through and so on). The tests caught all 12.
- **One real bug found and fixed.** A name made of only spaces was being accepted. Module 1 now trims it and refuses it, and there's a test so it stays fixed.

The security checks and the tests that prove each one are mapped in section 3 of the [test log](tests/test-log.md).

## Project requirements

- [x] Entry of first name, last name, ID, number of dependents and hours worked (Module 1)
- [x] Hourly rate pulled from a database, with the employee ID as the primary key (Module 2)
- [x] Gross pay: hourly rate × hours up to 40, plus overtime at 1.5× for hours over 40 (Module 3)
- [x] State tax at 5.6% and federal tax at 7.9%, both on the pre-tax amount (Module 4)
- [x] Pre-tax and post-tax amounts (`grossPay` and `netPay`)
- [x] Results recorded in a spreadsheet (Module 5)
- [x] All variables defined (system design, declared once in Module 0)
- [x] At least 3 modules (six)
- [x] Proof that security checks were applied
- [x] At least 10 test cases, with results
- [x] Team members write some of the pseudocode (Steven and Shenease. No work was received from Andrea)

## Decisions worth knowing

- **Dependents are only recorded.** They're saved in the spreadsheet but don't change any tax (confirmed by our instructor, Oct 11).
- **Unusual hours are confirmed and flagged, not refused.** Above 60 hours the clerk has to confirm, and the row is marked FLAGGED for review. Above 168 hours it can't be real, so it's refused.
- **The clerk never types a pay rate.** It only comes from the pay rates table, so if an ID isn't on file nobody gets paid under it.
- **An ID that's in the pay rates table twice is skipped.** This was Shenease's call. Using the first rate could lead to a wrong payment.
- **Each tax is rounded to the cent before it's subtracted,** so gross minus both taxes always equals net exactly.

## A note from me

The design held up better than the communication did. Agreeing on one shared variable list up front meant every module fit together the first time the whole program ran, even though they were written weeks apart. The harder part was keeping three people in sync (some of that is on me, since I was slow to reply at times and our first call didn't happen until the last week). If I did this again I'd set one standing check-in time in the first week and hand work off sooner when it stalls.

If we kept building, the next two things I'd add are a check that stops the same employee ID from being paid twice in one run, and a separate access code per clerk so there's a record of who ran payroll.

## Adding or changing a module

Everything can be done in the browser, nothing to install.

1. Open the module's file, click the pencil icon, and paste your pseudocode over the block between the two lines of three backticks.
2. Click **Commit changes** and write a short note about what you changed.
3. Keep the shared names from [system-design.md](docs/system-design.md) exactly as spelled, and keep `return` at the end of each module.

Rather not use GitHub? Send it in our IvyLearn Inbox thread and I'll add it with your name in the commit note.

---

All employees, IDs and pay rates in this repository are made up for testing.

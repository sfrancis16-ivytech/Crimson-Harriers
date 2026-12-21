# Payroll Program Project Plan

Final · December 20, 2026 · Prepared by Steven Francis

Crimson Harriers (Red Group 1) built a payroll program for 10 employees in pseudocode, split into six modules. All six are written and tested. Shenease's Module 2 came in on December 20 and is in the final program. What is left is the final submission, due the same day.

## 1. Team

- **Group name:** Crimson Harriers
- **Group leader:** Steven Francis. The leader is confirmed at the start of each meeting and can rotate if the team agrees.
- **Tool:** pseudocode, written in the style of our textbook, *Programming Logic and Design*.

| Member | Assigned | Delivered (as of Dec 20) | Participation |
| --- | --- | --- | --- |
| Steven Francis | Group leader and testing lead. System design, Module 0 (main program), Modules 3 and 4 (gross pay, taxes), Module 5 (record results) | Kickoff plan (Sept 26), GitHub repository (Oct 3), system design (Draft 3), hierarchy chart, Modules 0 (Draft 2) and 5, check-ins (Oct 4, Oct 18, Nov 22), test data, expected results and test log, final versions of Modules 0, 1, 3, 4 and 5, and the final test runs (Dec 16, 19 and 20) | Active |
| Shenease Guy | Module 1 (employee information), Module 2 (rate lookup), and the pay rates table | Accepted her modules (Sept 29). Asked to meet (Oct 18, Nov 22). Joined the Dec 16 Zoom call. Module 2, with a hand check of it (Dec 20) | Replies in the group discussion and the Inbox |
| Andrea Wilson | Module 3 (gross pay), Module 4 (taxes and net pay) | No draft | No reply to any group post since the project began |

## 2. Scope and success

We are building a payroll "program" in pseudocode. It takes each employee's information, looks up the pay rate, calculates gross pay, taxes and net pay, and records the results in a spreadsheet. No real code is written.

**Must have**

- Entry of first name, last name, ID, number of dependents and hours worked
- Hourly rate looked up from a database, with the employee ID as the primary key
- Gross pay: hourly rate × hours up to 40, plus overtime at 1.5× for hours over 40
- State tax at 5.6% and federal tax at 7.9%, both on the pre-tax amount
- Pre-tax and post-tax amounts
- Results recorded in a spreadsheet
- All variables defined, at least 3 modules, and every member writes some pseudocode
- Security checks, with proof they were applied
- At least 10 test cases, with results

**Nice to have**

- An access code before the program starts
- A menu, and a payroll summary with totals

**Out of scope**

- Real code in any programming language
- Social Security, Medicare and other withholding
- Deploying the program

**We are done when**

- every requirement in the project instructions is covered by a module
- at least 10 test cases have been run and pass
- every member has written part of the pseudocode
- each check-in and the final project are submitted on time

The people involved are the three team members and our instructor, who reviews each check-in and the final project.

## 3. Module breakdown and owners

The program is split into six modules plus a system design, and each one has a single owner.

| # | Module | What it does | Owner |
| --- | --- | --- | --- |
|  | System design | Hierarchy chart, shared variable list, and what each module must use and set | Steven |
| 0 | Main program | Access code, menu, repeating the payroll steps for 10 employees, calling every other module in order | Steven |
| 1 | Employee information | Entry of name, ID, dependents and hours, with a security check on each | Shenease |
| 2 | Rate lookup | Finds the hourly rate using the employee ID as the primary key. The pay rates table is the database | Shenease |
| 3 | Gross pay | Regular pay for hours up to 40, overtime at 1.5× for hours over 40 | Steven |
| 4 | Taxes and net pay | State tax at 5.6%, federal tax at 7.9%, net pay | Steven |
| 5 | Record results | Writes each employee's row to the spreadsheet, keeps the totals, shows the summary | Steven |
|  | Testing | Test cases, test log, full run of 10 employees | Steven (testing lead) |

![Hierarchy chart of the payroll program](hierarchy-chart.png)

The chart shows every module and the order the modules run in.

All shared variables are declared once, in the main program, and listed in the system design. That lets modules written separately use the same names. Modules 3 and 4 use the values set by Modules 1 and 2, and Module 5 uses the values from all of them.

**Ownership changes:** Andrea Wilson never replied, so Modules 3 and 4 moved to Steven (offered Oct 18, settled in Check-In #3 on Nov 22). Modules 1 and 2 stay assigned to Shenease. Steven wrote versions of both so the program could be finished and tested, and she can review, edit or replace them.

## 4. Schedule

Every step has an owner and a target date. Steps up to October 18 are history. The final due date is Sunday, December 20, 11:59 PM.

| Step | Owner | Target date | Status |
| --- | --- | --- | --- |
| Kickoff post with the proposed plan | Steven | Sept 26 | Done |
| System design and hierarchy chart; Modules 0 and 5, Draft 1 | Steven | Oct 3 | Done |
| Module 3 check-in submitted | Steven | Oct 4 | Done |
| Module 1 and Module 2, Draft 1 | Shenease | Oct 11 | Not received, moved to Dec 16 |
| Module 3 and Module 4, Draft 1 | Andrea | Oct 11 | Not received, moved to Steven |
| Test employees, expected results and the test log | Steven | Oct 17 | Done |
| Check-In #2 submitted; offer to take Modules 3 and 4 | Steven | Oct 18 | Done |
| Pay rates table, Module 0 Draft 2, system design Draft 3 | Steven | Nov 21 | Done |
| Backup drafts of Modules 1 to 4 and an integration dry run (10 employees, all pass) | Steven | Nov 21 | Done |
| Check-In #3 submitted | Steven | Nov 22 | Done |
| Modules 3 and 4 moved to Steven | Steven | Nov 22 | Done |
| Final versions of Modules 0, 3, 4 and 5; review versions of Modules 1 and 2 | Steven | Dec 16 | Done |
| Final test run: 10 employees and 67 scenarios | Steven (testing lead) | Dec 16 | Done, all pass |
| Final report and results workbook | Steven | Dec 16 | Ready for team review |
| First Zoom call | Steven, Shenease | Dec 16 | Held |
| Shenease writes her own version of Module 2 | Shenease | Dec 18 | Done Dec 20 |
| Second person check: Shenease hand-checks Modules 3 and 4 | Shenease | Dec 18 | Not received |
| Last test run, with Shenease's Module 2 | Steven | Dec 20 | Done, 10 of 10 and 68 of 68 pass |
| Final files uploaded to GitHub | Steven | Dec 19 | Done |
| Final project submitted by the leader; each member submits a peer evaluation | Steven; each member | Dec 20, 11:59 PM | Open |

## 5. Security

Security checks stop bad data at three points: when it is entered, before it is calculated, and before it is saved.

| Check | Module | Owner |
| --- | --- | --- |
| Access code with 3 tries. After the third wrong code the program ends | 0 | Steven |
| Menu choice must be 1, 2 or 3. Anything else is rejected and asked again | 0 | Steven |
| Every employee value is cleared before the next employee, so nothing carries over | 0 | Steven |
| Skipped employees are never sent to the pay calculations | 0 | Steven |
| Name is not blank, ID is in the right format, dependents is a whole number, hours is a number and not negative | 1 | Shenease |
| Unusual hours (above 60) must be confirmed by the clerk and are flagged for review | 1 | Shenease |
| Employee ID must be in the rate table exactly once, with a rate above zero | 2 | Shenease |
| Pay amounts must make sense before saving: rate above 0, gross and net not negative, net not more than gross | 5 | Steven |

All of these checks are written and tested. Skip confirmed that confirming and flagging unusual hours is fine as long as we explain it (Oct 11).

Every employee is given a status of OK, FLAGGED, SKIPPED or ERROR. The status is saved in the spreadsheet with the employee's row, which is our proof of what each check did.

## 6. Testing

Every module is tested on its own, and the whole program is run with 10 made-up employees.

- **Testing lead:** Steven Francis
- **Unit tests:** 68 scenarios across the six modules, all passing on Dec 20. The results are filled in at the end of each module file.
- **Integration test:** one full run of 10 employees, last repeated on Dec 20. Every cell matched the expected results calculated in advance (`data/payroll-results-sample.csv`).
- **Second person check:** Shenease checked Module 2 by hand with four employee IDs. The hand check of Modules 3 and 4 was not received.
- **Evidence:** the completed test log (`tests/test-log.md`) and the results spreadsheet, checked against the expected results in `data/payroll-results-sample.csv`.

Test cases for the full run (all pass):

| # | Scenario | Rate | Hours | Expected result |
| --- | --- | --- | --- | --- |
| 1 | Standard week | $18.00 | 40 | Gross $720.00, state $40.32, federal $56.88, net $622.80 |
| 2 | Part time | $21.00 | 32 | Gross $672.00, state $37.63, federal $53.09, net $581.28 |
| 3 | Overtime | $20.00 | 45 | Gross $950.00, state $53.20, federal $75.05, net $821.75 |
| 4 | Just past 40 hours | $25.00 | 40.5 | Gross $1,018.75, state $57.05, federal $80.48, net $881.22 |
| 5 | Heavy overtime | $16.00 | 60 | Gross $1,120.00, state $62.72, federal $88.48, net $968.80 |
| 6 | Zero hours | $30.00 | 0 | Accepted. All amounts $0.00 |
| 7 | Unusual hours | $22.00 | 80 | Clerk must confirm. Flagged. Gross $2,200.00, state $123.20, federal $173.80, net $1,903.00 |
| 8 | Negative hours | $19.50 | -5, then 38 | -5 rejected and asked again. Then gross $741.00, state $41.50, federal $58.54, net $640.96 |
| 9 | ID not in the rate table | not on file | 40 | Employee skipped. Row saved as SKIPPED |
| 10 | Letters in the hours field | $17.25 | "forty", then 40 | "forty" rejected and asked again. Then gross $690.00, state $38.64, federal $54.51, net $596.85 |

## 7. Communication and collaboration

We talk in the IvyLearn group and keep the pseudocode in a public GitHub repository.

- **IvyLearn group (Crimson Harriers):** the "Let's Get Started" discussion and an Inbox thread. Decisions and meeting notes are posted there so our instructor can see them.
- **GitHub:** one file per module, edited in the browser. The history shows who wrote what and when.
- **Members who prefer not to use GitHub** send their pseudocode in the Inbox thread, and the leader adds it with their name.
- **Meetings:** attendance and decisions are recorded in the meeting log below.
- **Changes to the plan:** reviewed at each check-in. Changes to shared variable names go through the leader, so the design page and the main program stay in step.

## 8. Meeting log

Our first Zoom call (Steven and Shenease) was on Wednesday, December 16. Shenease took on Module 2 and the hand check of Modules 3 and 4. Her Module 2 came in on December 20. Before that, decisions were made in the IvyLearn group discussions, the Inbox and the check-ins. Andrea has not replied to any post. The full log is in `check-ins/meeting-log.md`.

## 9. How the pseudocode uses the course concepts

| Concept | Where it shows up |
| --- | --- |
| Sequence | Main runs housekeeping, the menu and end of job in order. Module 4 is a straight sequence: state tax, federal tax, net pay |
| Selection | The menu choice, the overtime decision in Module 3, the status checks in main and Module 5 |
| Loops | The access code (3 tries), the menu, the 10-employee loop, each entry's 3 tries in Module 1, the digit count in the ID check, the search through the pay rates table |
| AND | Loop conditions such as `loggedIn = "N" AND attemptCount < MAX_ATTEMPTS`; the ID must be 4 characters AND 4 digits |
| OR | The sanity check in Module 5 (`netPay < 0 OR netPay > grossPay`); confirming with `Y` OR `y` |
| NOT | `NOT isNumeric(entry)` rejects letters in Module 1; `NOT eof` keeps the table search going in Module 2 |
| Security testing | Every check has a test case, mapped in section 3 of the test log |

## 10. Open questions

- [x] Group name: Crimson Harriers
- [x] Testing lead: Steven Francis
- [x] Should dependents affect tax? No, they are only recorded (instructor, Oct 11)
- [x] Reject unusual hours, or confirm and flag? Either is fine if explained; we confirm and flag (instructor, Oct 11)
- [x] Who writes Modules 3 and 4? Steven (settled Nov 22)
- [x] Employee ID format. 4 digits, such as 1001. Shenease can still change it
- [x] Is 60 the right limit for unusual hours, and should zero hours be flagged? 60, and zero is not flagged. Shenease can still change it

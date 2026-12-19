# Module 3: Gross Pay

**Owner:** Steven Francis (reassigned from Andrea Wilson) · **Status:** Final (Dec 16, 2026) · **Style:** textbook pseudocode (*Programming Logic and Design*)

## What this module does

`calculateGrossPay()` works out what the employee earned before taxes. It:

1. Pays every hour up to 40 (`REG_HOURS`) at the hourly rate.
2. Pays every hour over 40 at 1.5 times (`OT_RATE`) the hourly rate.
3. Adds the two together to get gross pay, the **pre-tax amount**.

Main only calls this module when the employee has not been skipped, so `hoursWorked` and `hourlyRate` have already passed the checks in Modules 1 and 2.

| Uses | Sets |
|---|---|
| `hoursWorked`, `hourlyRate`, `REG_HOURS`, `OT_RATE` | `regularPay`, `overtimePay`, `grossPay` |

## Security checks in this module

| Check | Where | What happens |
|---|---|---|
| Overtime is only paid on hours above 40 | the `if` in `calculateGrossPay()` | At 40 hours or fewer, `overtimePay` is set to 0, so overtime can never be negative. |
| Every pay amount is stored to the cent | `round()` on each amount | No fractions of a cent reach the taxes or the spreadsheet. |
| Bad hours and rates never get here | Modules 0, 1 and 2 | Negative hours, letters and unknown IDs are rejected or skipped before this module runs. |
| Results are double-checked before saving | Module 5, `recordResults()` | If a rate of 0 or a negative amount ever slipped through, the row would be marked `ERROR` and left out of the totals. |

## Pseudocode

```
calculateGrossPay()
   if hoursWorked > REG_HOURS then
      regularPay  = REG_HOURS * hourlyRate
      overtimePay = (hoursWorked - REG_HOURS) * hourlyRate * OT_RATE
   else
      regularPay  = hoursWorked * hourlyRate
      overtimePay = 0
   endif
   regularPay  = round(regularPay, 2)
   overtimePay = round(overtimePay, 2)
   grossPay    = regularPay + overtimePay       // the pre-tax amount
return
```

## Notes on the design

- **One decision, two paths.** This is a single selection (`if-then-else`). An employee either worked overtime or did not, so there is no need for a second `if`.
- **No new variables.** Every name comes from the shared list in `system-design.md`, and all of them are declared once, in main. Nothing is declared here.
- **Why `round()`.** `round(amount, 2)` rounds to the nearest cent, half a cent and up rounding up. With the test data every amount is already whole cents, so rounding changes nothing there. It protects the totals if a rate like $19.33 is ever paired with a fraction of an hour.
- **Constants, not numbers.** The module uses `REG_HOURS` and `OT_RATE` rather than 40 and 1.5, so a change to the overtime rule only has to be made in main's declarations.

## Test scenarios

Run on Dec 16, 2026 by following the pseudocode above statement by statement with a small trace script. Method and full log are in `tests/test-log.md`.

| # | Scenario | Input | Expected result | Actual | Pass/Fail |
|---|---|---|---|---|---|
| M3-1 | Standard week | 40 hrs, $18.00 | Regular $720.00, overtime $0.00, gross $720.00 | Regular $720.00, overtime $0.00, gross $720.00 | Pass |
| M3-2 | Part time | 32 hrs, $21.00 | Regular $672.00, overtime $0.00, gross $672.00 | Regular $672.00, overtime $0.00, gross $672.00 | Pass |
| M3-3 | Overtime | 45 hrs, $20.00 | Regular $800.00, overtime $150.00, gross $950.00 | Regular $800.00, overtime $150.00, gross $950.00 | Pass |
| M3-4 | Just past 40 hours | 40.5 hrs, $25.00 | Regular $1,000.00, overtime $18.75, gross $1,018.75 | Regular $1,000.00, overtime $18.75, gross $1,018.75 | Pass |
| M3-5 | Heavy overtime, at the 60-hour limit | 60 hrs, $16.00 | Regular $640.00, overtime $480.00, gross $1,120.00 | Regular $640.00, overtime $480.00, gross $1,120.00 | Pass |
| M3-6 | Zero hours | 0 hrs, $30.00 | Regular $0.00, overtime $0.00, gross $0.00 | Regular $0.00, overtime $0.00, gross $0.00 | Pass |
| M3-7 | Flagged hours, already confirmed | 80 hrs, $22.00 | Regular $880.00, overtime $1,320.00, gross $2,200.00 | Regular $880.00, overtime $1,320.00, gross $2,200.00 | Pass |
| M3-8 | Exactly 40 hours is not overtime | 40 hrs, $25.00 | Regular $1,000.00, overtime $0.00, gross $1,000.00 | Regular $1,000.00, overtime $0.00, gross $1,000.00 | Pass |
| M3-9 | Rounding to the cent | 41 hrs, $19.33 | Regular $773.20, overtime $28.995 rounds to $29.00, gross $802.20 | Regular $773.20, overtime $29.00, gross $802.20 | Pass |

# Module 4: Taxes and Net Pay

**Owner:** Steven Francis (reassigned from Andrea Wilson) · **Status:** Final (Dec 16, 2026) · **Style:** textbook pseudocode (*Programming Logic and Design*)

## What this module does

`calculateTaxes()` takes gross pay from Module 3 and works out what is withheld and what the employee takes home. It:

1. Calculates state tax at 5.6% (`STATE_TAX_RATE`) of gross pay.
2. Calculates federal tax at 7.9% (`FED_TAX_RATE`) of gross pay.
3. Rounds each tax to the nearest cent.
4. Subtracts both taxes from gross pay to get net pay, the **post-tax amount**.

Both taxes are taken from gross pay, the pre-tax amount. Federal tax is **not** calculated on what is left after state tax.

| Uses | Sets |
|---|---|
| `grossPay`, `STATE_TAX_RATE`, `FED_TAX_RATE` | `stateTax`, `fedTax`, `netPay` |

## Security checks in this module

| Check | Where | What happens |
|---|---|---|
| Each tax is rounded to the cent before it is used | `round()` on each tax | The amounts on the spreadsheet add up exactly: gross − state − federal = net, to the cent. |
| Net pay is worked out from the rounded taxes | last line of `calculateTaxes()` | There is no hidden fraction of a cent between the pre-tax and post-tax amounts. |
| Dependents do not change any tax | design decision | Confirmed by Skip on Oct 11. Dependents are only recorded. |
| Results are double-checked before saving | Module 5, `recordResults()` | If net pay ever came out negative or above gross pay, the row would be marked `ERROR` and left out of the totals. |

## Pseudocode

```
calculateTaxes()
   stateTax = round(grossPay * STATE_TAX_RATE, 2)
   fedTax   = round(grossPay * FED_TAX_RATE, 2)
   netPay   = grossPay - stateTax - fedTax      // the post-tax amount
return
```

## Notes on the design

- **Sequence only.** This module is a straight sequence of three steps with no decisions. The decisions about whether to calculate at all are made in main, which skips this module for any employee marked `SKIPPED`.
- **Why both taxes use `grossPay`.** The project instructions say both taxes come from the pre-tax amount. Using `grossPay` in both lines makes that easy to see and easy to test.
- **Why round each tax on its own.** A paycheck shows each tax as its own amount in dollars and cents. Rounding each one first, then subtracting, means the row on the spreadsheet always adds up. `round(amount, 2)` rounds half a cent up.
- **No new variables.** Every name comes from the shared list in `system-design.md` and is declared once, in main.

## Test scenarios

Run on Dec 16, 2026 by following the pseudocode above statement by statement with a small trace script. Method and full log are in `tests/test-log.md`.

| # | Scenario | Input (gross pay) | Expected result | Actual | Pass/Fail |
|---|---|---|---|---|---|
| M4-1 | Standard week | $720.00 | State $40.32, federal $56.88, net $622.80 | State $40.32, federal $56.88, net $622.80 | Pass |
| M4-2 | State tax rounds down | $672.00 | State $37.632 → $37.63, federal $53.088 → $53.09, net $581.28 | State $37.63, federal $53.09, net $581.28 | Pass |
| M4-3 | Overtime pay | $950.00 | State $53.20, federal $75.05, net $821.75 | State $53.20, federal $75.05, net $821.75 | Pass |
| M4-4 | Federal tax rounds down | $1,018.75 | State $57.05, federal $80.48125 → $80.48, net $881.22 | State $57.05, federal $80.48, net $881.22 | Pass |
| M4-5 | Both taxes round up | $741.00 | State $41.496 → $41.50, federal $58.539 → $58.54, net $640.96 | State $41.50, federal $58.54, net $640.96 | Pass |
| M4-6 | Zero gross pay | $0.00 | State $0.00, federal $0.00, net $0.00 | State $0.00, federal $0.00, net $0.00 | Pass |
| M4-7 | Large flagged check | $2,200.00 | State $123.20, federal $173.80, net $1,903.00 | State $123.20, federal $173.80, net $1,903.00 | Pass |
| M4-8 | Row adds up | any row above | gross − state − federal = net, to the cent | True on all 10 rows and the TOTALS row | Pass |
| M4-9 | Federal tax uses gross, not gross minus state | $1,000.00 | Federal $79.00 (not $74.58) | Federal $79.00 | Pass |

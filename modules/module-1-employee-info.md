# Module 1: Employee Information

**Assigned to:** Shenease Guy · **This version written by:** Steven Francis, for Shenease to review, edit or replace · **Status:** Ready for review (Dec 16, 2026) · **Style:** textbook pseudocode (*Programming Logic and Design*)

## What this module does

`getEmployeeInfo()` takes the payroll clerk's entries for one employee and checks each one before it is accepted. It:

1. Asks for the first name and last name. Neither can be blank.
2. Asks for the employee ID. It must be exactly 4 digits (`ID_LENGTH`).
3. Asks for the number of dependents. It must be a whole number from 0 to 20 (`MAX_DEPENDENTS`).
4. Asks for hours worked. It must be a number from 0 to 168 (`HOURS_IN_WEEK`). Hours above 60 (`MAX_HOURS`) must be confirmed by the clerk and are flagged.
5. Gives each entry 3 tries (`MAX_ATTEMPTS`). If an entry is still not valid after 3 tries, the employee is marked `SKIPPED` and the rest of the entry is not asked.

| Uses | Sets |
|---|---|
| `MAX_ATTEMPTS`, `ID_LENGTH`, `MAX_DEPENDENTS`, `MAX_HOURS`, `HOURS_IN_WEEK` | `empFirstName`, `empLastName`, `empID`, `numDependents`, `hoursWorked`, and `entryStatus` (to "FLAGGED" or "SKIPPED") |

## Security checks in this module

| Check | Where | What happens on bad input |
|---|---|---|
| First and last name cannot be blank, or only spaces | Name sections, `trim()` | "cannot be blank" and the clerk is asked again. |
| ID must be exactly 4 digits | ID section, with a loop that counts the digits | Letters, spaces, a minus sign, a decimal point or the wrong length are rejected and asked again. |
| Dependents must be a whole number from 0 to 20 | Dependents section | Letters, negatives, decimals such as 1.5, and numbers above 20 are rejected and asked again. |
| Hours must be a number | Hours section, `isNumeric()` | "forty" is rejected and asked again. |
| Hours cannot be negative or more than the hours in a week | Hours section | -5 or 200 is rejected and asked again. |
| Unusual hours must be confirmed | Hours section | Above 60, the clerk must enter Y. Confirmed hours are kept and the employee is marked `FLAGGED`. Anything else means the clerk enters the hours again. |
| Limited tries | Every section | After 3 bad tries the employee is marked `SKIPPED`. Main then skips the rate lookup and the pay modules, and Module 5 saves the row with zeros for rate, pay and taxes. |

## Pseudocode

The variables in `Declarations` are used only inside this module, so they are declared here. Every shared name comes from `system-design.md` and is declared once, in main.

```
getEmployeeInfo()
   Declarations
      string entry                          // what the clerk typed
      string confirmAnswer                  // Y to confirm unusual hours
      string validEntry                     // "Y" once the current entry passes its checks
      num    tries                          // tries used on the current entry
      num    pos                            // position of the character being checked
      num    digitCount                     // digits found in the ID

   // ---------- First name ----------
   tries = 0
   validEntry = "N"
   while validEntry = "N" AND tries < MAX_ATTEMPTS
      output "Enter the employee's first name: "
      input entry
      tries = tries + 1
      if trim(entry) = "" then
         output "First name cannot be blank."
      else
         empFirstName = trim(entry)
         validEntry = "Y"
      endif
   endwhile
   if validEntry = "N" then
      output "No first name after ", MAX_ATTEMPTS, " tries. Employee skipped."
      entryStatus = "SKIPPED"
   endif

   // ---------- Last name ----------
   if entryStatus <> "SKIPPED" then
      tries = 0
      validEntry = "N"
      while validEntry = "N" AND tries < MAX_ATTEMPTS
         output "Enter the employee's last name: "
         input entry
         tries = tries + 1
         if trim(entry) = "" then
            output "Last name cannot be blank."
         else
            empLastName = trim(entry)
            validEntry = "Y"
         endif
      endwhile
      if validEntry = "N" then
         output "No last name after ", MAX_ATTEMPTS, " tries. Employee skipped."
         entryStatus = "SKIPPED"
      endif
   endif

   // ---------- Employee ID ----------
   if entryStatus <> "SKIPPED" then
      tries = 0
      validEntry = "N"
      while validEntry = "N" AND tries < MAX_ATTEMPTS
         output "Enter the employee ID (", ID_LENGTH, " digits): "
         input entry
         tries = tries + 1
         digitCount = 0
         pos = 1
         while pos <= length(entry)
            if substring(entry, pos, 1) >= "0" AND substring(entry, pos, 1) <= "9" then
               digitCount = digitCount + 1
            endif
            pos = pos + 1
         endwhile
         if length(entry) = ID_LENGTH AND digitCount = ID_LENGTH then
            empID = entry
            validEntry = "Y"
         else
            output "The employee ID must be exactly ", ID_LENGTH, " digits."
         endif
      endwhile
      if validEntry = "N" then
         output "No valid employee ID after ", MAX_ATTEMPTS, " tries. Employee skipped."
         entryStatus = "SKIPPED"
      endif
   endif

   // ---------- Dependents ----------
   if entryStatus <> "SKIPPED" then
      tries = 0
      validEntry = "N"
      while validEntry = "N" AND tries < MAX_ATTEMPTS
         output "Enter the number of dependents: "
         input entry
         tries = tries + 1
         if NOT isNumeric(entry) then
            output "Dependents must be a number."
         else
            numDependents = toNumber(entry)
            if numDependents < 0 OR numDependents > MAX_DEPENDENTS OR numDependents <> trunc(numDependents) then
               output "Dependents must be a whole number from 0 to ", MAX_DEPENDENTS, "."
               numDependents = 0
            else
               validEntry = "Y"
            endif
         endif
      endwhile
      if validEntry = "N" then
         output "No valid number of dependents after ", MAX_ATTEMPTS, " tries. Employee skipped."
         entryStatus = "SKIPPED"
      endif
   endif

   // ---------- Hours worked ----------
   if entryStatus <> "SKIPPED" then
      tries = 0
      validEntry = "N"
      while validEntry = "N" AND tries < MAX_ATTEMPTS
         output "Enter the hours worked this week: "
         input entry
         tries = tries + 1
         if NOT isNumeric(entry) then
            output "Hours must be a number, such as 40 or 37.5."
         else
            hoursWorked = toNumber(entry)
            if hoursWorked < 0 OR hoursWorked > HOURS_IN_WEEK then
               output "Hours must be from 0 to ", HOURS_IN_WEEK, "."
               hoursWorked = 0
            else
               if hoursWorked > MAX_HOURS then
                  output hoursWorked, " hours is unusual. Enter Y to confirm, or anything else to re-enter: "
                  input confirmAnswer
                  if confirmAnswer = "Y" OR confirmAnswer = "y" then
                     entryStatus = "FLAGGED"
                     validEntry = "Y"
                  else
                     hoursWorked = 0
                  endif
               else
                  validEntry = "Y"
               endif
            endif
         endif
      endwhile
      if validEntry = "N" then
         output "No valid hours after ", MAX_ATTEMPTS, " tries. Employee skipped."
         entryStatus = "SKIPPED"
      endif
   endif
return
```

## Notes on the design

- **Built-in functions.** `isNumeric()` and `toNumber()` follow the textbook's approach to validating a data type: the entry is read as text, checked, and only then turned into a number. `length()` gives the number of characters in a string, `substring(text, start, count)` gives part of it, `trunc()` drops anything after the decimal point, and `trim()` removes spaces from the start and end of an entry. Without `trim()`, a name of only spaces would count as filled in.
- **Why the ID is checked one character at a time.** `isNumeric()` would accept "10.5" or "-100", which are not valid IDs. The inner loop counts the digits, and the ID is accepted only when it has exactly 4 characters and all 4 are digits. The ID stays a string, so an ID such as 0420 keeps its leading zero.
- **One pattern, used five times.** Each entry uses the same loop: try up to `MAX_ATTEMPTS` times, stop as soon as the entry is valid. The loop condition joins two tests with `AND`, the confirm check joins two with `OR`, and `NOT isNumeric()` reverses a test, so this module shows all three logic operators.
- **Why each section sits inside `if entryStatus <> "SKIPPED"`.** Once one entry fails, there is no reason to keep asking about that employee. Main sees `SKIPPED` and moves on to the next employee.
- **Unusual hours.** Hours above 60 are paid once confirmed and flagged for review, as Skip allowed on Oct 11. Hours above 168, the number of hours in a week, cannot be real for a weekly payroll, so they are rejected outright.
- **Zero hours** is accepted and not flagged. An employee on leave can have a zero week.
- **New constants.** `ID_LENGTH`, `MAX_DEPENDENTS` and `HOURS_IN_WEEK` are declared in main.

## Test scenarios

Run on Dec 16, 2026 by following the pseudocode above statement by statement with a small trace script. Method and full log are in `tests/test-log.md`.

| # | Scenario | Input | Expected result | Actual | Pass/Fail |
|---|---|---|---|---|---|
| M1-1 | All entries valid | Ana, Lopez, 1001, 2, 40 | All five values saved; status stays `OK` | All five values saved, status OK | Pass |
| M1-2 | Blank first name, then valid | blank, then Ana | "First name cannot be blank", then accepted | Blank rejected, then Ana accepted | Pass |
| M1-3 | Blank last name three times | blank, blank, blank | "No last name after 3 tries"; status `SKIPPED`; ID, dependents and hours are not asked | SKIPPED after 3 blanks, nothing else asked | Pass |
| M1-4 | ID with letters, then valid | 10A1, then 1001 | "must be exactly 4 digits", then accepted | 10A1 rejected, 1001 accepted | Pass |
| M1-5 | ID too short, too long, decimal | 101, 10011, 10.5 | All three rejected; status `SKIPPED` after the third | All three rejected, status SKIPPED | Pass |
| M1-6 | ID with a leading zero | 0420 | Accepted and kept as "0420" | Kept as "0420" | Pass |
| M1-7 | Dependents not whole or out of range | 1.5, -1, then 2 | 1.5 and -1 rejected; 2 accepted | 1.5 and -1 rejected, 2 accepted | Pass |
| M1-8 | Dependents above the limit | 25, then 3 | 25 rejected; 3 accepted | 25 rejected, 3 accepted | Pass |
| M1-9 | Negative hours | -5, then 38 | -5 rejected; 38 accepted; status `OK` (integration case 8) | -5 rejected, 38 accepted, status OK | Pass |
| M1-10 | Letters in hours | "forty", then 40 | "forty" rejected; 40 accepted; status `OK` (integration case 10) | "forty" rejected, 40 accepted, status OK | Pass |
| M1-11 | Unusual hours, confirmed | 80, then Y | Hours 80 kept; status `FLAGGED` (integration case 7) | 80 kept after Y, status FLAGGED | Pass |
| M1-12 | Unusual hours, not confirmed | 80, then N, then 40 | 80 not kept; asked again; 40 accepted; status `OK` | 80 dropped after N, 40 accepted, status OK | Pass |
| M1-13 | Exactly 60 hours | 60 | Accepted without a confirm; status `OK` (integration case 5) | 60 accepted with no confirm, status OK | Pass |
| M1-14 | Zero hours | 0 | Accepted; status `OK` (integration case 6) | 0 accepted, status OK | Pass |
| M1-15 | More hours than a week has | 200, then 40 | 200 rejected; 40 accepted | 200 rejected, 40 accepted | Pass |
| M1-16 | Names of only spaces | three spaces, then Ana; one space, then Lopez | Both rejected as blank; Ana and Lopez accepted | Both rejected as blank, then Ana and Lopez accepted | Pass |
| M1-17 | Unusual hours refused three times | 80, N, three times | "No valid hours after 3 tries"; hours stay 0; status `SKIPPED` | "No valid hours after 3 tries", hours 0, status SKIPPED | Pass |

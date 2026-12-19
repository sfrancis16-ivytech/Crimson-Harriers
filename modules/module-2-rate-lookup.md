# Module 2: Rate Lookup

**Assigned to:** Shenease Guy · **This version written by:** Steven Francis, for Shenease to review, edit or replace · **Status:** In use until Shenease's own version comes in (she took Module 2 at the Dec 16 call) · **Style:** textbook pseudocode (*Programming Logic and Design*)

## What this module does

`getHourlyRate()` finds the employee's hourly rate in the pay rates database, using the employee ID as the primary key. It:

1. Opens the pay rates table (`PAY_RATES_FILE`, which is `data/pay-rates.csv`).
2. Reads one record at a time until it finds the record whose ID matches `empID`, or runs out of records.
3. Closes the table.
4. Sets `hourlyRate` if the ID was found and the rate on file is above zero. Otherwise it marks the employee `SKIPPED`.

Main only calls this module when the employee has not been skipped in Module 1, so `empID` is always a valid 4-digit ID here.

| Uses | Sets |
|---|---|
| `empID`, `PAY_RATES_FILE` | `hourlyRate`, and `entryStatus` (to "SKIPPED" when the ID is not on file) |

## The pay rates table

This is the database the project asks for in Module 8. Each employee ID appears once, so the ID is the table's **primary key**.

| Field | Type | Key | Meaning |
|---|---|---|---|
| Employee ID | string, 4 digits | Primary key | Matches `empID` from Module 1 |
| Hourly Rate | num | | Dollars per hour |

The table is stored as `data/pay-rates.csv`, which opens as a spreadsheet. The first line holds the field names.

## Security checks in this module

| Check | Where | What happens |
|---|---|---|
| Employee ID must be on file | after the search loop | "is not on file", the employee is marked `SKIPPED`, and no pay is calculated. |
| Rate on file must be above zero | after the search loop | A rate of 0 or less is treated as a bad record. The employee is marked `SKIPPED` and the rate is not used. |
| The search stops at the first match | loop condition `found = "N"` | Because the ID is the primary key, there is only ever one match. |
| The table is always closed | `close rateFile` | The file is closed whether or not the ID was found. |
| The rate cannot be typed in by the clerk | design | The rate only comes from the table, so a clerk cannot pay someone a rate that is not on file. |

## Pseudocode

The variables in `Declarations` are used only inside this module, so they are declared here.

```
getHourlyRate()
   Declarations
      InputFile rateFile
      string    headerLine                  // the field names on the first line
      string    fileID                      // Employee ID of the current record
      num       fileRate                    // Hourly Rate of the current record
      string    found = "N"

   open rateFile PAY_RATES_FILE
   input headerLine from rateFile           // skip the field names
   input fileID, fileRate from rateFile     // read the first record
   while NOT eof AND found = "N"
      if fileID = empID then
         hourlyRate = fileRate
         found = "Y"
      else
         input fileID, fileRate from rateFile
      endif
   endwhile
   close rateFile

   if found = "N" then
      output "Employee ID ", empID, " is not on file. Employee skipped."
      entryStatus = "SKIPPED"
   else
      if hourlyRate <= 0 then
         output "The rate on file for employee ID ", empID, " is not valid. Employee skipped."
         hourlyRate = 0
         entryStatus = "SKIPPED"
      endif
   endif
return
```

## Notes on the design

- **The textbook's file pattern.** This is the priming read and loop from the textbook's chapter on files: read the first record before the loop, then read the next record at the bottom of the loop until `eof` (end of file) is reached. The extra `found = "N"` test in the loop condition stops the search as soon as the ID is found.
- **Why the rate is not entered by the clerk.** The project instructions say the rate comes from a database with the employee ID as the primary key. Keeping the rate out of the clerk's hands is also a security check in itself.
- **Why `FLAGGED` is not changed here.** If Module 1 flagged the hours, the status stays `FLAGGED` when the rate is found. This module only ever changes the status to `SKIPPED`.
- **Opening the table for each employee.** Opening and closing the table once per employee keeps the module self-contained and keeps main unchanged. With 10 employees the cost is small. A real database would use an index on the primary key instead of reading every record.
- **In a database system.** There the whole search loop becomes one query: `SELECT HourlyRate FROM PayRates WHERE EmployeeID = empID`. The contract stays the same: found sets `hourlyRate`, not found sets `SKIPPED`.
- **New constant.** `PAY_RATES_FILE = "pay-rates.csv"` is declared in main.

## Test scenarios

Run on Dec 16, 2026 by following the pseudocode above statement by statement with a small trace script. Method and full log are in `tests/test-log.md`.

| # | Scenario | Input | Expected result | Actual | Pass/Fail |
|---|---|---|---|---|---|
| M2-1 | ID on the first record | 1001 | Rate $18.00; status unchanged | Rate $18.00, status OK | Pass |
| M2-2 | ID in the middle | 1005 | Rate $16.00 | Rate $16.00, status OK | Pass |
| M2-3 | ID on the last record | 1010 | Rate $17.25; loop ends without reaching `eof` | Rate $17.25, status OK, stopped before end of file | Pass |
| M2-4 | Rate with cents | 1008 | Rate $19.50 | Rate $19.50, status OK | Pass |
| M2-5 | ID not on file | 9999 | "9999 is not on file"; status `SKIPPED`; rate stays 0 (integration case 9) | "9999 is not on file", SKIPPED, rate 0 | Pass |
| M2-6 | Flagged employee found | 1007 with status `FLAGGED` | Rate $22.00; status stays `FLAGGED` | Rate $22.00, status still FLAGGED | Pass |
| M2-7 | Rate of 0 on file | a test record with rate 0.00 | "rate on file is not valid"; status `SKIPPED` | Rate 0.00 refused, status SKIPPED (test table) | Pass |
| M2-8 | Leading zero kept | 0420 when the table holds "0420" | Found, because both IDs are compared as strings | "0420" found, rate $20.00 (test table) | Pass |
| M2-9 | Table closed every time | Any lookup, found or not | `close rateFile` runs in both cases | Table closed once in both lookups | Pass |
| M2-10 | Negative rate on file | a test record with rate -15.00 | "rate on file is not valid"; rate reset to 0; status `SKIPPED` | Rate -15.00 refused and reset to 0, status SKIPPED (test table) | Pass |

# Check-In #3 (Module 6)

**Prepared by:** Steven Francis, group leader · **Due:** Sunday, November 22, 2026, 11:59 PM · **Status:** Submitted Nov 22, 2026, 9:19 PM

This is the draft text of the Word document for the Module 6 check-in. The copy submitted in IvyLearn is the final wording. Shenease replied later that same evening and asked to meet (see the meeting log).

## 1. Group leader and members

I am still serving as group leader and testing lead for the Crimson Harriers. Our membership has not changed since the last check-in, though the way the work is divided has (see section 6).

| Member | Role | Assigned work |
|---|---|---|
| Steven Francis | Group leader, testing lead | System design, Module 0 (main program), Module 5 (record results), testing, and now Modules 3 and 4 |
| Shenease Guy | Team member | Module 1 (employee information), Module 2 (rate lookup) and the pay rates table |
| Andrea Wilson | Team member | Originally Modules 3 and 4. No contact since the project began |

## 2. How the collaboration tools are working

Our GitHub repository is still the home for the project, and it has been reliable. Each module has its own file, the history shows who changed what, and anyone can read the work from a browser without installing anything. My newest work (the updated design, main program, test log and backup modules) is finished and staged on my computer, but I have not committed it to GitHub yet. I plan to commit it once I hear back from Shenease, so the repository reflects where her parts stand.

The IvyLearn group discussion and Inbox remain our main channels, and this is where the tools have fallen short for us. Shenease suggested a Zoom call on October 18, but we have not been able to meet virtually. I have since asked her to send her parts, and she has not responded yet. For my part, I work Sunday to Wednesday, with overtime coming in the holiday season on Fridays 😫, so keeping the work moving in writing has been the most practical option for me.

The group Files area has not been used. I asked for module drafts there by October 25 and none arrived, so the repository will stay the single place for our work. Anything a teammate sends me through the Inbox, I will add to it with their name in the notes.

## 3. Who did not attend the group meeting or virtual sessions

We have not held a group meeting, in person or virtually, so there is no attendance to report. All of our planning so far has happened in the group discussion and in these check-ins. Andrea Wilson has not taken part in any of it, and Shenease has not been reachable since October 18. If we do meet before the final submission, attendance and decisions will go in our meeting log.

## 4. Who did not participate in the plan processing

Andrea Wilson has not replied to a single post since the project began, and no work has arrived for Modules 3 and 4. Shenease Guy stayed in contact through October 18, although her drafts of Modules 1 and 2 have not arrived. I have asked her for them directly and am waiting on her reply.

### Your question from November 14

Skip, you asked whether I am still counting on Andrea. Honestly, I am not. I wrote drafts of Modules 3 and 4 so the program no longer depends on her, and both passed a full test run on my end. I plan to add them under my name. If Shenease replies and would like to take one of them, I am still open to that, and our final report will show who wrote each part.

Thank you for asking. I would rather tell you plainly where we stand than hand in a plan that looks better than it is.

## 5. Updated development plan

Since Check-In #2 the plan has grown in three ways. The design is now complete enough to test, the whole program has been run from start to finish, and the schedule has been reset around the December 20 due date so it no longer depends on any one teammate.

### What changed since October 18

- System design Draft 3 adds the pay rates database, with the employee ID as its primary key, along with four new constants for the entry checks.
- Module 0 Draft 2 declares those constants, so every shared name is still declared once, in main.
- Modules 3 and 4 (gross pay, then taxes and net pay) are drafted, each with its own security notes and test scenarios.
- I wrote placeholder versions of Modules 1 and 2 that follow the design, so the full program could be tested without waiting. If Shenease sends her own pseudocode, hers will replace them.
- A dry run of all 10 test employees matched every expected value to the cent: 9 paid (1 flagged), 1 skipped and 0 errors, with total gross pay of $8,111.75 and net pay of $7,016.66.
- Our module files now hold 64 test scenarios, up from 22 at the last check-in.
- All of this is staged locally and will be committed to GitHub once I hear back from Shenease.

### Reset schedule

| Step | Owner | Target date |
|---|---|---|
| Reply on Modules 1 and 2 | Shenease | Nov 29 |
| Commit staged work to GitHub | Steven | Nov 29 |
| Modules 3 and 4 committed under my name | Steven | Nov 29 |
| Modules 1 and 2 in the repository (hers, or the placeholders) | Shenease, or Steven | Dec 4 |
| Unit tests by a second member | Team (Steven if needed) | Dec 6 |
| Final drafts after fixes | Each owner | Dec 11 |
| Official integration test | Steven | Dec 13 |
| Final report drafted | Steven, with input from each member | Dec 16 |
| Review of the full submission | Team | Dec 18 |
| Final submission and peer evaluations | Steven; each member | Dec 20 |

### Sequence, selection, loops and logic in our pseudocode

| Concept | Where it appears |
|---|---|
| Sequence | Main runs the login, the menu and the end of job in order. Module 4 is a straight sequence: state tax, federal tax, net pay. |
| Selection | The menu choice, the overtime decision in Module 3, and the status checks in main and Module 5. |
| Loops | The access code (3 tries), the menu, the 10-employee loop, three tries per entry in Module 1, and the search through the pay rates table. |
| AND | An ID is accepted only when it has 4 characters AND all 4 are digits. |
| OR | Module 5 marks a row ERROR when net pay is below zero OR above gross pay. |
| NOT | NOT isNumeric() rejects letters in the hours field, and NOT eof keeps the rate search going. |

### Security testing

Every security check is tied to at least one test case in our test log. The entry checks now cover blank names, IDs that are not exactly four digits, dependents that are not whole numbers, and hours that are negative, not numeric or more than the 168 hours in a week. Hours above 60 still require the clerk's confirmation and are flagged for review, as you approved on October 11.

## 6. Who owns which section

| Section | Owner | Status |
|---|---|---|
| System design | Steven | Draft 3, staged |
| Module 0: Main program | Steven | Draft 2, staged |
| Module 1: Employee information | Shenease | Asked for her draft; placeholder ready |
| Module 2: Rate lookup and pay rates table | Shenease | Asked for her draft; placeholder ready |
| Module 3: Gross pay | Steven (taking over from Andrea) | Draft done, staged |
| Module 4: Taxes and net pay | Steven (taking over from Andrea) | Draft done, staged |
| Module 5: Record results | Steven | Draft 1, in the repository |
| Testing | Steven (testing lead) | Dry run passed; official run Dec 13 |

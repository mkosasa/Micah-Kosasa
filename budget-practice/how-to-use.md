# Master Budget Practice: how to use it

Open the page (claude.ai artifact link, or `budget-practice.html` in any browser; it works offline and on a phone).

## What it is
A practice generator for the group master budget problem. Every "Problem #" is a different manufacturer with fresh numbers, laid out the way Study Guide 1 lays it out: four quarters plus a Year column.

Schedules, in budget order:
1. Sales budget
2. Production budget (units)
3. Direct materials purchases
4. Direct labor
5. Factory overhead (with depreciation pulled out as non-cash)
6. Cost per unit and COGS (Study Guide method: DM + DL + variable OH)
7. SG&A
8. Cash receipts (her matrix layout: "From Q1 sales", "From Q2 sales"...) and ending A/R
9. Cash paid for materials and ending A/P
10. Cash budget with financing (her rules: interest on the beginning loan; borrow to the minimum; repay the smaller of the excess or the loan; round to the dollar)
11. Budgeted income statement (extra; see caveat below)

Every problem is generated so the cash budget has at least one borrowing quarter and one repayment quarter, like the study guide.

## Four ways to practice
- **Guided practice**: one schedule at a time. Grey = given, blue = carried from an earlier schedule, white = you compute. "Hint" gives the formula; "Show" gives the arithmetic for that row; "Check" turns boxes green or red.
- **Exam run**: every schedule on one page, no hints, carried rows blank too, with a timer. "Grade my exam" scores it and shows the arithmetic under every box.
- **Formula drill**: 19 flashcards of the rules. Cards you miss come back first.
- **My progress**: your score per schedule and your exam runs, so you can see the weakest two schedules. Saved in that browser only.

## Exam-length (harder) problems
Pick **Exam-length (harder)** in the top bar. Problem numbers 500000 and up are always exam-length, so a teammate who loads the number gets the same version. Compared with Study Guide 1 they add:
- messier numbers: odd sales units, decimal pounds, hours and rates, and 15% to 35% inventory policies
- beginning inventories that don't follow the policy percentage (as if from a physical count)
- collections spread over three quarters, so beginning A/R has a piece in both Q1 and Q2 and ending A/R has two pieces
- a slower materials payment split
- interest rates like 1.25% per quarter

The Exam run shows a 60-minute target. Schedule 12 (ending balance sheet items) is new in both modes.

## Group use
Read your teammates the Problem # (top bar). Typing it in and pressing Load gives everyone the same company, so you can split schedules or compare answers.

## Things to know
- Inventory conventions follow Study Guide 1: Q4 ending finished goods uses next year's Q1 sales; Q4 ending raw materials uses next year's Q1 SALES × lbs per unit × %. Q1 beginning inventories are given.
- Materials payments, depreciation and SG&A are linked into the cash budget here. Study Guide 1 gives one lump "Var, Fixed & SG&A" payment instead. The financing logic is the same either way.
- The income statement (schedule 11) is not in Study Guide 1, and I am not certain which layout she wants (variable unit cost with fixed overhead as a line, versus absorption cost). Check it against her video before relying on it.
- Answers within $1 count as correct, to allow for rounding.

## Matched to her Study Guide video (checked 2026-12-06)
- **Year column of the cash budget**: she does NOT add up the quarterly borrowings and repayments. She computes the Year column down on its own: preliminary = Q1 beginning cash + the year's receipts − the year's payments, then net repayment = the smaller of (Year preliminary − minimum) or the beginning-of-year loan. Year ending loan and ending cash must match Q4. She said this is the part that "separates the people that got 100 from the people that got 90." The tool now grades it her way.
- **Negative preliminary balance**: borrow enough to get back to zero, then the full minimum on top (the same as minimum − preliminary).
- **Tie-out checks she uses**: each quarter's sales = cash part + credit part; total receipts added down = added across; ending A/R + Q4 cash part = Q4 sales.
- **Rounding**: she rounds each cash and credit split to the dollar and says yours may differ by a dollar. The $1 tolerance covers that.
- Her video covers only the cash receipts and cash budget. Production, materials, labor and overhead still follow the Study Guide 1 spreadsheet.

# OFC – Orbital Fitness Challenge leaderboard

Live page: https://fxdarshan.github.io/OP-Walkathan-2026/

The page has two tabs:

- **Leaderboard**: podium, standings, each walker's fuel toward this week's target, and the weekly check.
- **Enter steps**: how steps get on the board.

## Rules the page applies

- The challenge runs 16 December 2026 to 16 January 2027.
- Each week (Wednesday to Tuesday) needs a total of 70,000 steps. The final 4 days (13 to 16 January) need 40,000. There is no daily minimum.
- Missing a week's total puts a walker out. A week is checked one day after it ends, so late screenshots can still be entered.
- "Low fuel" is only a heads-up: the walker would need more than 12,500 a day for the rest of the week.
- The top 3 totals among walkers still in win.

## Where the steps come from

Steps are entered in a Google Form. The form's answers go to a Google Sheet, which is published to the web as CSV. The page reads that CSV and refreshes every 2 minutes. Google can take about 5 minutes to show new answers.

- The sheet needs columns whose headings contain **Name**, **Date** and **Steps** (a Timestamp column is fine too).
- Names are matched ignoring capitals and extra spaces. A dropdown of walkers in the form keeps them consistent.
- If the same walker and date are entered twice, the newest entry counts.

## Settings (data.json)

- `sheetCsv`: the published CSV link of the answers sheet.
- `formUrl`: optional. If set, the Enter steps tab shows a button that opens the form for anyone who visits the page. Leave it empty to keep the form private.
- `dailyAverage`: 10000, which sets the 70,000 and 40,000 targets.

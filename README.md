# OFC – Orbital Fitness Challenge leaderboard

A live leaderboard for the team's one-month walking challenge, 16 December 2026 to 16 January 2027.

- `index.html` is the whole page: podium, leaderboard, weekly minimum check, copyable standings text and the organizer panel.
- `data.json` holds the walkers and their daily steps. The page reads it on every visit.

## Rules the page applies

- Ranking is by total steps from 16 Dec to 16 Jan.
- Weeks run Wednesday to Tuesday from the start date: 16–22 Dec, 23–29 Dec, 30 Dec–5 Jan, 6–12 Jan, then a final 4-day stretch, 13–16 Jan.
- Each week needs an average of 10,000 steps a day: 70,000 for a full week, 40,000 for the final 4 days. A walker who misses any week is shown as out and drops from the final rankings.
- A week is judged one day after it ends, so late screenshots can still be logged.
- "At risk" means a walker needs more than 12,500 steps a day to reach the current week's minimum in time.
- The daily average is set by `dailyAverage` in `data.json`.

## Updating each day

1. Open the live page with `#organizer` at the end of the address.
2. Pick the day, type each walker's steps (or paste lines like `Priya 12,450`), and press **Save this day**.
3. Press **Publish to GitHub** (needs a fine-grained token for this repo with Contents read and write), or press **Copy data.json** and paste it over `data.json` on GitHub, then commit.
4. The live page updates within a few minutes. Press **Copy standings** to post the day's text in the team chat.

Edits stay in the organizer's browser until they are published.

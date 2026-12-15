# OFC – Orbital Fitness Challenge leaderboard

A live leaderboard for the team's one-month walking challenge, 16 December 2026 to 16 January 2027.

- `index.html` is the whole page, with three tabs: Leaderboard (podium, rankings, copyable standings), Weekly (each walker's week totals and who is out) and Add steps (walkers, daily steps, publishing).
- `data.json` holds the walkers and their daily steps. The page reads it on every visit.

## Rules the page applies

- Ranking is by total steps from 16 Dec to 16 Jan.
- Weeks run Wednesday to Tuesday from the start date: 16–22 Dec, 23–29 Dec, 30 Dec–5 Jan, 6–12 Jan, then a final 4-day stretch, 13–16 Jan.
- Each week needs a total of 70,000 steps, and the final 4 days need 40,000. Only the week's total counts: there is no daily minimum. A walker whose total falls short in any week is shown as out and drops from the final rankings.
- A week is judged one day after it ends, so late screenshots can still be logged.
- "At risk" is only a heads-up: the walker would need more than 12,500 steps a day for the rest of the week to make the total. It never removes anyone.
- `dailyAverage` in `data.json` (10,000) sets the minimums: 7 × 10,000 for a full week, 4 × 10,000 for the final stretch.

## Updating each day

1. Open the live page and go to the **Add steps** tab.
2. Add walkers once. Each day, pick the day, type each walker's steps (or paste lines like `Priya 12,450`), and press **Save this day**.
3. Press **Publish**. The first time, follow the one-time token setup shown under it (a fine-grained token for this repo only, with Contents read and write). Or press **Copy data.json instead** and paste it over `data.json` on GitHub, then commit.
4. The live page updates within a few minutes. Press **Copy standings** to post the day's text in the team chat.

Edits stay in the organizer's browser until they are published.

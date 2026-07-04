# Update World Cup Match Data

Fetch the latest World Cup 2026 knockout stage results from Wikipedia and update `data/world-cup-2026.js` with confirmed teams and scores.

## Steps

1. **Fetch current data** from Wikipedia — use raw wikitext via `curl`, not the `WebFetch` tool.

   `WebFetch` summarizes pages through an LLM pass and has given contradictory/hallucinated
   answers for live score data (e.g. inventing match numbers, or claiming a played match had
   no result). For scores and confirmed teams, always pull the source wikitext directly:

   ```
   curl -s "https://en.wikipedia.org/w/index.php?title=<PAGE>&action=raw" -o <scratchpad>/<page>.wiki
   ```

   Relevant pages (note: match results for the Round of 32 live on their own subpage, transcluded
   into the main knockout page via `{{#lst:...}}`):
   - `2026_FIFA_World_Cup_knockout_stage` — Round of 16 onward. Section headers like
     `===Argentina vs Egypt===` reveal the real team names for a fixture as soon as both are
     known, even before that match is played (its `{{football box}}` will have empty
     `goals1=`/`goals2=` until kickoff happens).
   - `2026_FIFA_World_Cup_round_of_32` — Round of 32 results. Each match is a
     `{{#invoke:Football box|main ... score=... goals1=... goals2=...}}` block; a filled-in
     `score=` (and non-empty goals, or `aet=yes`/`penaltyscore=`) means the match is final and
     names the winner.
   - `2026_FIFA_World_Cup_group_stage` — group standings, for resolving "Winner Group X" /
     "Runner-up Group X" / "Best 3rd-Placed Team" placeholders.

   Grep the downloaded wikitext for the team names or section headers you care about rather
   than reading the whole file — these pages run 500-2000+ lines.

2. **Read the current data file**: `data/world-cup-2026.js`

3. **For each knockout match** (matches 73 and above), compare the Wikipedia data to the current file entry and apply these updates where applicable:

   - If **both teams are now known**: set `teamA` and `teamB` to the real country names, set `teamsConfirmed: true`.
   - If **only one team is known**: replace that team's placeholder (`"Winner Group X"` / `"Runner-up Group X"`) with the real country name; leave the other placeholder and keep `teamsConfirmed: false`.
   - If **the 3rd-place group pool has been narrowed** (e.g. `"Best 3rd-Placed Team (Groups A/B/C/D/F)"` → `"Best 3rd-Placed Team (Groups C/D/F)"`): update the string to reflect the current narrowed pool.
   - Only set `teamsConfirmed: true` when **both** `teamA` and `teamB` are real country names — never when either is still a placeholder.

4. **Do not touch** group stage matches (matches 1–72) or any field other than `teamA`, `teamB`, and `teamsConfirmed`.

5. After editing, print a summary table of what changed: match number, old values, new values.

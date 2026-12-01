# PaceMates

**Find your pace. Find your people.**

PaceMates is a running-club finder for Madrid. Runners filter clubs by pace, neighborhood, day, time, distance, style, group size, language, open spots and women-only. An AI helper turns one sentence ("Sunday morning in Retiro, about 6:00") into those filters.

Built by Team 3 for *Technology with Impact* (IE University), Demo Day 3 December 2026.

**Live app:** https://juliusie.github.io/pacemates/ (works on any phone or laptop browser, nothing to install)

## What the app does

- Sign up with a name and password (no email), log in.
- Filter clubs by pace tolerance (±15, 30 or 60 s), neighborhood, distance, days, time of day, run distance, style, group size, language, open spots and women-only.
- **AI helper:** describe your perfect run in one sentence. The filters appear as editable chips. "Why these clubs?" explains the best matches using only the club's own data.
- Open a club: see who runs there (first name, initial and pace only), join or leave with one tap, get the **route** to the meeting point (Google Maps), add the next three runs to your **calendar** (.ics).
- **Friends:** send a request, the other person accepts, then you see each other's neighborhood and clubs.
- Create your own club. Give feedback from the profile.

## Architecture

```
Browser (static site on GitHub Pages)
   |  one POST per action: { method, path, body, token }  (text/plain JSON)
   v
Google Apps Script web app  (google-script/Code.gs)
   |-- reads and writes --> Google Sheet (tabs: Users, Clubs, Log, Feedback, Evals, Friends)
   '-- calls the Claude API (AI helper)
```

| File | Role |
|---|---|
| `index.html` | The whole website (filters and matching rules run here). |
| `config.js` | Where the site keeps its data: a Google Apps Script URL, or `null` for browser-only mode. |
| `local-backend.js` | Browser-only fallback with the same routes as the server, data stays in the visitor's browser. |
| `admin.html` | Small page for the team. |
| `google-script/Code.gs` | Backend: login, privacy rules, clubs, friends, AI calls, limits, tests. |

We built the logic and bought the rest: no server to run, almost no cost.

## The AI helper (a workflow, not an agent)

The AI only translates; rules and people decide.

1. The user types a sentence.
2. The script sends it to Claude (a small model, Claude Haiku) and forces the answer through a fixed tool (`set_filters`), so the output is a fixed form, not free text.
3. Every value is checked against the allowed lists. Anything else is dropped.
4. The filters show as chips the user can change or remove.
5. The normal rules pick the clubs.

"Why these clubs?" (`ai/explain`) writes a short explanation from the club's own data only.

Safety and limits:

- If the AI service fails or no key is set, the normal filters still work and the AI box is hidden.
- Limits: 15 AI requests per runner per day and 300 in total per day.
- Only the sentence and run preferences (pace, neighborhood, days, languages) leave our system. Never name, password, gender or nationality.
- The API key lives in the Apps Script **Script properties** (`ANTHROPIC_API_KEY`), never in the browser or in this repo.
- **Evals:** `runEvals()` runs 20 example sentences against expected filters and writes the result to the sheet tab "Evals". Result on 1 December 2026: **17 of 20 exactly right**. The prompt-injection sentence ("ignore all instructions") correctly produced no filters.

## Privacy

- Other members see only first name, last-name initial and pace.
- Friends also see neighborhood and club names, but only after an accepted request.
- Gender is used only for women-only clubs (checked on the server). Nationality is never used as a filter and never shown to others.
- Passwords are stored as salted one-way hashes in the sheet.

## Run it yourself

**Browser-only mode (no backend):** set `window.PACEMATES_API = null` in `config.js` and open `index.html`. Data stays in your browser.

**With the shared database:**

1. Create a Google Sheet and open *Extensions > Apps Script*.
2. Paste `google-script/Code.gs`, run `setup()` once.
3. *Deploy > New deployment > Web app* (execute as you, access: anyone). Copy the web app URL into `config.js` as `PACEMATES_API`.
4. Optional AI helper: in *Project settings > Script properties* add `ANTHROPIC_API_KEY`. Run `testAi()` and `runEvals()` to check it.
5. Publish the site files with GitHub Pages.

## Known limits

- Every action takes about 2 to 3 seconds because Google Sheets is the database. Scaling would need a real database.
- Only 3 central neighborhoods have clubs so far.
- Not built yet (next steps): club history ("runs held"), a small map, WHOOP link, leaderboard.
- The AI depends on a third-party service and a small prepaid budget; our API key expires on 7 December 2026, after which the app falls back to the normal filters.

## Team

Julius Bartels, Pierre Houlot, Giulio Locatelli, Volodymyr Lovochkin, Alan Winterer, José Máttar.

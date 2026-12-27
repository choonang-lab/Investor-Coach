# CLAUDE.md: Investor Coach

> **Read `~/app-kit/APPS.md` first** (on the owner's Mac): how the apps connect, one session per app, the `todo.json` contract for the Today hub, privacy and token rules. Update it if this change alters how apps connect.

A private investing-coach PWA built around four failure modes: analysis errors, selling winners early or
holding losers, overtrading or impulse, and too many ideas without the conviction to size. Single-file
vanilla HTML/CSS/JS (`index.html`) + `sw.js` + `manifest.json` + icons. No build step, no dependencies,
no live market data (the user types prices in).

## The loop
- **Decide** (before acting): thesis, variant view, kill criteria, P(right), conviction, size, emotions,
  planned or not, framework verdict, pre-flight checklist. Unplanned, hot-state, over-budget or fear-sells
  go into a cool-off (`settings.coolHours`); "Do it anyway" is logged as `override`.
- **Decide is side-aware (v4):** it opens on a type picker (put money in / take money out / re-check / no
  position). Trim, Sell and Hold get their own form: shares now/after, why-sell chips, clean-slate test, the way
  back in, a **value check** (my value, bull value, bad-case price -> price/value, bull weight needed, right size,
  dollar regret table), a step-by-step **sale plan** (`tranches`, shown on Today when due; skipping needs a written
  fact), and a "Before you sell/hold" checklist (`PRE_SELL`, `PRE_HOLD`). A trim or sale that follows a rule or the
  framework (`riskReducing`) is never cooled off; fear-only sales still are. `settings.port` (optional portfolio
  value) turns shares into % of portfolio via `derive()`.
- **Step plans (v8):** Buy, Add, Trim and Sell can be split into 2–12 steps (`planCard`, `trancheList`), **by date**
  (daily … monthly; averaging over time) or **by price** (a ladder, `draft.lad`), in equal shares or equal dollars
  (`usesDollars`; a sale by date always uses equal shares). Dated steps show on Today when due; price steps wait on
  Book (`planLine`) with Done/Skip, and Today nudges them. Done asks for an optional fill price; `edge()` scores from
  `avgFill(d)` when fills exist. An open plan for a ticker makes any other trade on it an off-plan warning. Plan meta is
  stored as `plan {mode, split, gap}`, `totSh`, `totAmt`; steps carry `{n, of, date|null, px|null, sh, amt, st, why, at, fill}`.
- **Guarded edit (v7):** Edit / Correct facts on each decision (Review → All decisions, and Book). Within
  `EDIT_HOURS` (24 h) of `at`, the Decide form reopens with `draft.editId` and saving overwrites the decision in place
  (`applyFullEdit`, sale plan rebuilt only if no step is done yet). After that only facts can change (`vEditFacts` /
  `saveFacts`: ticker, date, price, shares, size, up/dn, value/bull/bad, kind, open step dates); the reasoning is
  locked and the user adds dated amendments instead. **Keep the reasoning lock: it is what makes the scorecard honest.**
- **Ideas (v9):** Decide opens on "A new idea": Set aside (`pass`) or Dive or Watch (`watch`), the user's newsletter
  triage call (`~/investment-dashboard/triage/README.md`). Watch has its own fields (author check in `variant`, "What wakes
  it up?" in `kill`, shown as "Wakes up if") and a confidence slider (`p`). Both are reviewed at 30/90/365 days; edge counts a
  rising price for Watch (dir 1) and a falling one for Set aside. Book shows them under **Ideas**. Type ids stay `pass`/`watch`.
  **v18 (owner asked 19 Dec 2026, after the CGON review): Decide is split.** The picker offers **Judge an idea** (`draft.mode='idea'`,
  `vIdea`) or a trade/hold (`TRADE_IDS`). The idea form is the four questions the owner kept: 1 what has to happen (`mech` M/I/B +
  `pay`), 2 rough maths (**v19, owner asked 19 Dec: two prices** `hi`/`lo` vs `px` → `up`/`dn` saved rounded; the app shows the break-even odds
  `dn/(up+dn)` as "about 1 in N" and asks `beat` yes/no/unsure; `nomath='yes'` = "I can't do the maths", hides the prices; v18's typed `odds` is only read for old
  entries — the owner found guessing odds the hard part), 3 "only works if" (`only`) + is it the author's claim
  (`auth` believe/doubt/mine; the old Q5 folded in), 4 the call last (`type` pass/watch, `kill` = wake-up, required on Watch, `p`,
  `mins`). No trade buttons, mood, framework or pre-flight. `thesis` is composed (`ideaThesis`: "[Intent] pay") so Book and old
  readers still work. Old Q3 "fits my system" was dropped (box-filling; the idea-cap warning covers it). Old ideas without `pay`
  open with `pay = thesis` and keep their `variant` (shown as "Author would be wrong about"). Type ids stay pass/watch.
  Learn lost its weekly "N due" counts in the same build (ideas-first: lessons fill gaps, no schedule).
- **Source (v16, owner asked 16 Dec 2026):** ideas (`pass`/`watch`) have a `src` field, link or text, shown in Book › Ideas (`srcHtml`, link tappable) and in
  Review. It counts as a fact, so it can be added after the 24-hour lock (Edit → Correct the facts). Trades save it empty.
- **Text boxes grow to fit** (`fitTA`/`fitAll`, v11): every textarea sizes to its text, or to its full placeholder
  guidance when empty; re-fit on render, input, `<details>` toggle and resize. Put long guidance in a textarea, not an input.
- **Today**: rule of the day (Leitner boxes, weighted toward
  the categories of mistakes tagged in reviews), nudges (reviews due, framework gaps, size/conviction
  mismatch, stale theses, idea cap). **The daily check-in (state, urge, prompt) was removed in v14 (12 Dec 2026) at the
  owner's request**: their problem is selling winners early / holding losers, decided at trade time, not daily urges.
  Old `D.days` state/urge/note data is kept (Review's trade chart still reads past urges); don't re-add the card unless asked.
- **Saturday check (v17, owner asked 19 Dec 2026):** `satFetch` reads `saturday-check.json` beside the backup in the private data
  repo (same token; cached in `ic_sat`, not backed up), on start and when the app comes back (30-min throttle). `satCard` on Today
  lists the items; a `how:journal` item clears when a buy/add/trim/sell/hold on every ticker is logged after the file's `at`;
  `how:claude` items get a Done tick in `D.sat[date][n]` (merged by `mergeIn`). Older than 8 days → "Late". Open items add one line
  to `todo`. The file is written by the owner's weekly cloud check; this repo never holds its content.
- **To judge (v22, owner asked 26 Dec 2026):** a checklist at the top of Decide of new newsletter ideas not logged yet, one checkbox each. `tjFetch`
  reads `to-judge.json` (`{at, ideas[{id, tk, name, date, link, from, added, closed}]}`) beside the backup (same token; cached in `ic_tj`, not backed up).
  A tick is `D.tj[id]` = time, `0` = unticked (never delete the key: the merge would tick it again). Logging the idea (same link, or same ticker as pass/watch
  on or after the post date) ticks it. Ticked ones stay for the day, then go; five open at most, hidden after 28 days. **Judge** opens the idea form with ticker
  and source filled. Name, date and link only: never the claimed upside or Claude's view (the owner's call stays unanchored). Nothing goes to `todo`/Today hub.
  Written by `~/investment-dashboard/to_judge.py`; this repo never holds its content.
- **Tab badges (v23, owner asked 27 Dec 2026):** a number only for what can be finished now. Today = `todayCount()`: Saturday check items due today or
  overdue, dated plan steps due, finished cool-offs (never the rule, the lesson, standing warnings or reviews). Review = reviews due. Decide gets a plain dot,
  not a count, when an open idea's id is not in `ic_tj_seen` (this phone only, not backed up); it clears when the list is on screen. Ideas have no deadline, so no number there.
- **Book**: latest decision per ticker; money-at-risk bars. **Sizing = loss budget / bad-case fall, capped at
  maxPos** (the user's own framework rule: max-tolerable-loss / downside). Budgets: `settings.lossSpec` (speculative)
  and `settings.lossCore` (core), as % of portfolio; each held decision carries `kind` (spec|core) and `dn` (bad-case
  fall %). Conviction is recorded and scored but no longer sets size (v2).
- **Learn** (v3, extended v5): an 8-week, 20-lesson plan (`MODS`, `LESSONS`, `CASE`, `CASE2`; plan length
  comes from `PLAN_WEEKS`). Module 6 "When the story changes" uses a second made-up company (Harbor Clinics). Each lesson =
  idea, why it is hard, worked example on a made-up company (Northwind or Harbor Clinics, per lesson `co`), steps, optional calculator
  (`breakeven`, `size`, `regret`; inputs kept in `ic_tools`, not backed up), a drill on the user's own book, a
  self-check and a linked rule card. **Active reading (v15, owner asked 16 Dec 2026):** a lesson opens as Guess → Read → Recall → Apply
  (`lessonStage`; `learn.pre` first guess, `learn.said` recall line, `learn.st` step reached). The guess reuses the self-check
  question with no right/wrong shown until the end; the Today card never shows the idea first. The guess can be skipped; the recall step needs one line.
  The capstone and finished lessons open at Apply. **Keep examples fictional: never the user's real tickers or positions.**
- **Review**: checkpoints at 30/90/365 days, weekly reflection, scorecard (process-vs-outcome matrix,
  calibration + Brier, behaviour cost table, sell regret, recurring mistake tags).

## Privacy: the Pages repo is PUBLIC
- **Never put the user's tickers, positions, sizes or journal entries in this repo.** The seeded rulebook
  (`RULES`) holds generic lessons only.
- The journal lives in the device's localStorage (`ic_data`). Automatic backup goes to a **separate private
  repo** via a fine-grained token kept only in `ic_gh` (never in backup files).
- On iOS, deleting the home-screen icon deletes the journal. Never advise a reinstall without
  backup -> restore -> verify.

## Conventions
1. **Bump both markers on every release:** `const BUILD = 'vN'` in `index.html` and `const CACHE = 'ic-vN'`
   in `sw.js`.
2. **Parse-check after every edit:**
   `node -e "const fs=require('fs');new Function(fs.readFileSync('index.html','utf8').match(/<script>([\s\S]*)<\/script>/)[1]);console.log('parse OK')"`
   Any extra `<script>` tag must carry an attribute so this regex still finds the app code.
3. **Preview at phone width before shipping** (launch config `investor-coach`, port 8766), seed test data
   via localStorage, check `document.documentElement.scrollWidth === 375`, then clear it.
4. **Data shape is append-friendly:** `decisions[id] = {id, at, date, type, tk, px, size, conv, p, up, dn, kind, shNow, shAfter, mine, bull, bad, back,
   tranches[{n, of, date, sh, st(''|done|skip), why, at}], thesis, variant, kill, premortem, why[], planned, fw, fwWhy, clean, emo[], pre{}, flags[], status
   (cooling|done|dropped), coolUntil, doneAt, droppedAt, override, cps{30|90|365: {at, px, th, pr, tags[], note}}, edits[{at, kind(full|facts), changed[]}],
   amend[{at, t}]}`;
   `days[YYYY-MM-DD] = {state, urge, note, card, cardDone}`; `weeks[monday] = {emo, rule, change, at}`;
   `cards[id] = {box, due, off}`; `myCards[id] = {id, cat, t, why, pre, deleted}`; `deleted[id] = iso`;
   `learn = {start, done{lessonId: date}, drills{lessonId: text}, checks{lessonId: optionIndex}}`.
   Rule, lesson, tag and emotion ids are data keys: never rename or reuse them.
5. **Merge never drops data:** restore and GitHub sync use `mergeIn` (device wins per field, missing
   fields filled; `deleted` tombstones stop a deleted decision coming back). Keep it that way.
6. Colours are CSS tokens with a dark-mode override; never hard-code colours in markup.
7. **Look = Personal App Kit (v12):** `~/app-kit` tokens pasted at the top of `<style>`, `<html data-domain="invest">` (navy).
   Old names `--card`/`--mute` are aliases of `--surface`/`--muted`. Screen header = `main>.kicker` (eyebrow) + `main>.h2`
   (Archivo 800 title); card kickers are muted. Build marker sits at the bottom of Today.
8. **Frame (v21, 24 Dec 2026):** shared App Kit frame (`~/app-kit/DESIGN.md`, Layout shell): icon-and-word tab bar, scrolling header with the app name on the first tab and the tab name elsewhere, More page in the shared order and words, a Theme switch (`ic_theme`, phone only). The sticky top bar is gone: trades used this month shows on Today and on Decide. `hdr(eyebrow, title)` opens each tab. The File path field shows only if a non-default path is saved. Learn moves into More after 31 Jan 2027 (at most five tabs).

# 💡 Feature Ideas

A running list of low-risk, additive enhancements for the NCLEX Pro Simulator.
Each idea is scoped to fit the single-file, vanilla HTML/CSS/JS architecture with
no build step and no new dependencies.

---

## ✅ Already shipped

- **Portable progress export/import** — download/upload a JSON of stats and
  progress from `localStorage`. See `exportProgress()`, `triggerImport()` and
  `importProgressFile()`, wired to the `💾 Save` / `📂 Load` buttons.
- **Study streak counter** — current and best consecutive-day streaks, derived on
  the fly from unique dates in `progressData.sessions`. Shown in the header pill
  and on the progress dashboard. See `gameStats()`.
- **Ranks, XP and badges** — ten nursing-career ranks, an XP formula weighted
  toward accuracy and consistency, and 17 unlockable badges. All derived from
  `progressData`, so nothing new is stored and older exports still work. See
  `RANKS`, `BADGES` and `gameSnapshot()`.
- **Question-bank validator** — `tools/validate-questions.mjs` checks the bank for
  the structural faults that break the app at runtime.
- **Haptics** — vibration patterns for answers, combo milestones, unlocks and
  rank-ups, with a persisted toggle and honest handling of platforms that don't
  support the Vibration API. See `buzz()` and `initHaptics()`.
- **Live combo streak** — consecutive-correct counter during a session, with
  milestone toasts. Accuracy only, never timed. See `registerAnswerFeedback()`.
- **Daily goal** — a 20-question target with a progress ring, giving the day
  streak something concrete to aim at. See `dailyProgress()`.
- **Weakest-domain focus practice** — the *Focus Areas* rows are now buttons that
  start a session filtered to that domain. See `practiceDomain()`. *(This was
  idea #1 on the list below.)*
- **Flagged questions, spaced review and keyboard shortcuts** — formerly ideas
  #1, #2 and #4. See `flagQuestion()`, `isDue()` and the `keydown` handler.
- **Daily quests** — see `questsFor()`.
- **Session resume** — see `saveSession()` and `resumeSession()`.
- **NCLEX item formats, case studies and partial credit** — see `RENDERERS`,
  `itemScore()`, `startCase()` and `buildExam()`.
- **Even option lengths** — the key was the longest option in 82% of
  multiple-choice questions; now 20%. The validator reports the share.
- **Exam date** — a countdown and daily pace on the home screen. See `examPlan()`.
- **Notes** — a line in your own words under any explanation, kept in backups. See
  `renderNote()` and `mergeNotes()`.
- **Find a question** — search the bank by topic and practice the matches. See
  `findMatches()`.
- **Report a question** — a link under each explanation opens a GitHub issue with the
  question number filled in. Nothing else is sent. See `ISSUES_URL`.
- **Print stats** — the Stats page prints in a light theme. See the `beforeprint` handler.
- **Badge progress bars** — locked badges show `cur / target` instead of being
  binary.

---

## 1. Daily challenge

The daily *goal* (20 questions) now exists; a daily *challenge* would be the next
step — a fixed 10-question set seeded by the calendar date, so everyone studying
that day gets the same questions and can compare. `_stableOrder()` already
provides the deterministic seeded shuffle to build it from.

## 2. Source and review date per question

`CONTRIBUTING.md` now asks authors to name the guideline and year behind any
question that turns on a threshold, age or drug regimen. Making that a structured
field — `source: "USPSTF 2021"`, `reviewed: "2026-09"` — would let the validator
flag questions that haven't been rechecked in N years, and surface the citation in
the rationale panel. The highest-value idea on this list for long-term accuracy.

## 3. Real adaptive testing

Needs a difficulty rating per question, which the bank doesn't have yet. Until
then the exam mode is labelled a simulation, not CAT.

---

*These are proposals only — implement incrementally, keeping each change isolated
and testable in the single-file app.*

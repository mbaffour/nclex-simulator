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
  toward accuracy and consistency, and 20 unlockable badges. All derived from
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
- **Daily challenge** — ten questions picked by the date, so everyone gets the same
  set, with a shareable result and no server. See `dailySet()` and `shareDaily()`.
- **Exam date** — a countdown and daily pace on the home screen. See `examPlan()`.
- **Notes** — a line in your own words under any explanation, kept in backups. See
  `renderNote()` and `mergeExtras()`.
- **Reading links and review dates** — `ref` and `reviewed` on each question, shown under
  the explanation. The validator warns when a question has gone 24 months unchecked. See
  `renderSource()` and `REFS`.
- **Lab values** — adult ranges on the Review page, with a hide-the-numbers self-test. If
  a range changes in the questions, change it in `LABS` too.
- **Find a question** — search the bank by topic and practice the matches. See
  `findMatches()`.
- **Report a question** — a link under each explanation opens a GitHub issue with the
  question number filled in. Nothing else is sent. See `ISSUES_URL`.
- **Print stats** — the Stats page prints in a light theme. See the `beforeprint` handler.
- **Adaptive testing** — the exam and "Match my level" practice pick each question from
  the last answers. See `dealNext()`.
- **Badge progress bars** — locked badges show `cur / target` instead of being
  binary.

---

## 1. Measured difficulty ratings

Adaptive testing is built, but its `ease` numbers are AI estimates. Replacing them with
real results needs answers from many students. The app sends nothing anywhere, so that
would take volunteers sharing their exported progress files.

---

*These are proposals only — implement incrementally, keeping each change isolated
and testable in the single-file app.*

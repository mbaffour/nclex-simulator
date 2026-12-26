# 🩺 NCLEX Pro Simulator

> *"Nurses don't get coffee breaks. Coffee gets nurse breaks."*

A Next Gen NCLEX practice simulator built with love for nursing students preparing for licensure. Features instant built-in rationales, spaced review of the questions you miss, full-length exam simulations with unfolding case studies, all 8 clinical domains, and matrix and bow-tie Next Gen items.

**Built for Peyton, who passed and is now an ICU nurse. You did it. 💙**

---

## ✨ Features

| Feature | Details |
|---|---|
| **Practice Modes** | Practice (tutor), Exam Simulation, Next Gen NCLEX, Rapid Review |
| **Question Types** | Multiple choice, select all that apply, dosage calculation, ordered response, drop-down, highlight, matrix, bow-tie, and six-step case studies |
| **Clinical Domains** | All 8 NCLEX domains covered |
| **Clinical Rationales** | Built-in expert rationale and clinical insight per question |
| **Exam Simulation** | 85 or 150 questions with three case studies, mixed roughly like the NCLEX-RN test plan; no going back, no feedback until the end. Adaptive by default: 85 to 150 questions that get harder or easier as you answer |
| **Review Queue** | Missed questions come back at growing intervals until you know them |
| **Resume** | Close the tab mid-session and pick up where you left off |
| **Keyboard** | `1`–`6` choose, `Enter` submit/next, `F` flag, `←` `→` move |
| **Clock** | Optional on-screen timer; average pace is tracked in your metrics |
| **Score Breakdown** | Domain-level performance tracking with visual charts |
| **Ranks & XP** | 10 nursing-career ranks, earned by answering — accuracy counts for more than volume |
| **Daily Challenge** | Ten questions a day, the same for everyone, with a spoiler-free result to share |
| **Exam Countdown** | Set your exam date for a countdown and an honest daily pace |
| **Topic Search** | Find questions on any topic or drug and practice them as a set |
| **Reading Links** | Most explanations link to a free nursing text, and all show when they were last checked |
| **Lab Values** | Normal adult ranges, the same ones the questions use, with the numbers hidden for self-testing |
| **Your Own Notes** | Write a line under any explanation; notes are kept in your backup |
| **Report a Question** | Each explanation links to a GitHub issue with the question number filled in |
| **Study Streaks** | Consecutive-day tracking, so showing up daily is worth something |
| **Daily Quests** | Three small goals a day, never based on speed |
| **Badges** | 20 unlockable badges, with progress bars showing how close you are |
| **Live Combos** | Consecutive-correct counter during a session, with milestone feedback |
| **Haptics** | Vibration feedback for answers, milestones and unlocks (Android; toggleable) |
| **Focus Practice** | Tap your weakest domain to start a session in it |
| **Themes** | Eight scrub-inspired themes, five light and three dark. Murmur the mascot changes outfit to match |
| **Sounds** | Optional short tones for answers and milestones, off by default |
| **Domain Stars** | Up to three stars per domain, for right answers and accuracy together |
| **Zero Setup** | Single HTML file — open in any browser, no install needed |

---

## 🏥 Clinical Domains

- Management of Care
- Safety & Infection Control
- Health Promotion & Maintenance
- Psychosocial Integrity
- Basic Care & Comfort
- Pharmacology & Parenteral Therapies
- Reduction of Risk Potential
- Physiological Adaptation

---

## 🚀 Quick Start

**Option 1 — Just open it:**
```
Download nclex_simulator.html → double-click → study!
```

**Option 2 — GitHub Pages (live link):**

The simulator is hosted live at:
👉 **[https://mbaffour.github.io/nclex-simulator/nclex_simulator.html](https://mbaffour.github.io/nclex-simulator/nclex_simulator.html)**

No installation. No login. Just click and go.

**Option 3 — Install it as an app:**

The simulator is a Progressive Web App, so you can put it on your phone's home
screen and it will **work with no signal at all** — a service worker caches the
whole thing on first load. Useful on a commute, or in a hospital with dead spots.

| Platform | How |
|---|---|
| **iPhone / iPad** | Open the link in **Safari** → tap **Share** (□↑) → **Add to Home Screen**. It must be Safari; Chrome on iOS can't install web apps. |
| **Android** | Open in Chrome → menu (⋮) → **Install app** / **Add to Home Screen**. |
| **Desktop** | Chrome or Edge → the install icon (⊕) in the address bar. |

It launches full-screen with its own icon, no browser chrome, and your progress
keeps working exactly as before.

> **One thing worth knowing on iOS:** progress is stored in `localStorage`, and
> iOS clears script-writeable storage for *websites* that go unused for 7 days.
> Apple exempts installed home-screen apps from that, which is a good reason to
> install rather than bookmark — but the exemption isn't a cast-iron guarantee,
> and iOS treats the installed app and Safari as separate storage. Use the
> **Save backup** button on the You tab to export your progress JSON now and then. That file is
> yours, it survives anything, and **Load backup** brings it straight back.

---

## 🧠 Study Modes

### 📖 Practice Mode
Study with instant feedback after each question. Rationale, NCLEX tip, and built-in clinical insight shown immediately. Best for learning new material.

### 🎯 Exam Simulation
The adaptive exam runs 85 to 150 questions, the real exam's shortest and longest lengths, with up to five hours on the clock. Every exam has three case studies and a mix of all question formats, drawn in roughly the proportions of the NCLEX-RN test plan. No going back, no feedback until the end, and an on-screen calculator throughout. Results show your score both ways: all-or-nothing, and with the partial credit the NCLEX gives. Fixed exams of 85 or 150 questions are there too.

The adaptive exam picks each question to match how you're doing. From question 85 it stops once it is 95% sure you're above or below the app's own 65% goal. That goal is not the NCLEX passing standard. The difficulty ratings are AI estimates, never measured on real test takers, so the result can't predict whether you'd pass.

Practice and Rapid 25 have a **Match my level** option that does the same, aimed at questions you'd get right about three times in four.

### 🧠 Next Gen NCLEX (NGN)
16 unfolding case studies, each one client, six linked questions and a chart that keeps changing, plus stand-alone bow-tie, matrix, drop-down and highlight items. The 2023+ NCLEX format.

### ⚡ Rapid Review
High-yield 25-question sprint. Perfect for daily warmup or that final week grind.

---

## 🎮 Ranks, Streaks & Badges

Grinding 2,110 questions is a slog. So the simulator keeps score of more than
your percentage.

**Ranks.** You climb ten ranks as you study, from *Pre-Nursing* up through
*Clinical Rotation*, *NCLEX Candidate*, *ICU RN*, and finally
*Nurse Preceptor*. The Rewards tab shows your career path and exactly how far
the next one is.

**XP rewards the right things.** A correct answer is worth five times a wrong
one, every study day pays out, and each badge is worth a chunk. Steady daily
practice will out-earn a single panicked cram session — which is also how you
actually pass.

**Streaks.** Your current and best consecutive-day streaks are on the
Rewards tab, and the current one is at the top of Home. Study today or yesterday and the
streak lives; skip two days and it resets. (Your best streak is kept forever.)

**Live streaks while you study.** Answer correctly and a combo counter appears in
the exam header, turning gold from 10 up, with milestone messages as you climb.
It counts *consecutive correct answers only*, never speed; nothing here is timed,
because rushing to protect a combo is exactly the habit you don't want going into
the exam. Miss one and it simply starts over.

**Haptics.** Distinct vibration patterns for a correct answer, a wrong one, a
combo milestone, a badge unlock and a rank-up, so the feedback registers without
you looking. Toggle it on the You tab; the setting sticks.
Web vibration works on Android browsers — iOS Safari doesn't implement it at all,
so the switch is hidden there. Haptics are never the
only feedback for anything.

**Daily quests.** Three a day: answer 20 questions, plus two that rotate, such as
covering four domains or fixing three questions you missed before. Each is worth
30 XP. None of them rewards speed. Any session at all keeps your day streak
alive; the quests are extra.

**The review queue.** Miss a question and it is due again straight away. Get it
right and it comes back after 1, 3, 7 and then 16 days before it leaves the
queue. Miss it again and it starts over.

**Metrics that tell you what to do next.** The Stats tab shows recent
accuracy against the stretch before it, accuracy weighted roughly like the test
plan, a trend by study day, a 12-week activity map, and every domain ranked
weakest first. Tap a domain to practice it. Domains with fewer than 10 answers
are marked as early data rather than judged.

**20 badges** to collect, including:

| | | |
|---|---|---|
| 👣 **First Steps** — finish your first session | 💯 **Century Club** — 100 questions | 🏔️ **Four Digits** — 1,000 questions |
| 🧭 **Full Sweep** — practice all 8 domains | 🎯 **Flawless** — 100% on a session of 10+ | 🔬 **Sharp Practice** — hold 80%+ over 200 questions |
| 🔥 **On a Roll** — 3 days running | 🗓️ **Thirty Days** — 30 days running | 🧠 **Domain Specialist** — 80%+ in a domain |
| 🌐 **Polymath** — master 4 domains | ⏱️ **Marathoner** — a 75+ question session | 📈 **Comeback** — follow a rough session with an 80%+ one |
| ⚡ **Combo Master** — 15 correct in a row | 🔁 **Second Look** — fix 25 questions you once missed | 📜 **Quest Log** — complete 15 daily quests |

Locked badges show how close you are — `225 / 500` beats a grey square.

After every session you'll see the XP you earned and anything you just unlocked.

All of it is computed from the progress data you already have — so if you've been
saving progress JSON since before any of this existed, load it and your rank,
streak and badges will be waiting.

---

## 💊 Nursing Meme Disclaimer

This simulator includes rotating nursing humor because if you're not laughing, you might be crying, and neither helps your O2 sat. The memes are medically inaccurate but emotionally accurate.

---

## 🛠️ Tech Stack

- **Vanilla HTML/CSS/JS** — zero dependencies, zero build step
- **Progressive Web App** — installable, works fully offline via a service worker
- **Built-in clinical rationales** — curated insight bundled with each question
- **Embedded fonts** — Fredoka and Figtree, so nothing is fetched from anywhere
- **CSS Grid & Flexbox** — responsive layout
- **CSS Custom Properties** — full theming system

---

## 🤝 Contributing

Want to add questions, or found one that's wrong? Please read
**[CONTRIBUTING.md](CONTRIBUTING.md)** — it covers the full question schema for
every question type, the clinical accuracy policy, and what makes an error
report actionable.

The short version:

```js
{
  id: 2111,
  domain: "pharmacology",      // management | safety | health | psychosocial
                               // basic | pharmacology | reduction | physio
  type: "mcq",                 // mcq | sata | calc | order | cloze | highlight | ngn_matrix | ngn_bowties
  stem: "A nurse is caring for...",
  options: ["A. ...", "B. ...", "C. ...", "D. ..."],
  correct: 2,                  // index for mcq, array of indices for sata
  rationale: "Option C is correct because...",
  tip: "NCLEX tip: ...",
  tags: ["pharmacology", "safety"]
}
```

Two things before you commit:

```bash
node tools/validate-questions.mjs      # must print OK
```

and apply every question-bank change to **both** `nclex_simulator.html` and
`nclex_public.html` — they share the bank.

### 🩺 Found a wrong answer?

Guidelines change, and questions go stale. If you spot one, open an issue with
the question `id`, what it should say, and the guideline with its year. You don't
need to write the patch — the sourcing is the hard part, and it's the most
valuable thing you can contribute.

Questions waiting for a clinician's eye are in
**[CLINICAL_CHECK.md](CLINICAL_CHECK.md)**. Corrections are logged in
**[CLINICAL_REVIEW.md](CLINICAL_REVIEW.md)** and
contributors are credited in **[ACKNOWLEDGMENTS.md](ACKNOWLEDGMENTS.md)**.

---

## ⚖️ Disclaimer

This is an **unofficial** practice tool created for educational purposes. NCLEX® is a registered trademark of NCSBN. This simulator is not affiliated with, endorsed by, or sponsored by NCSBN. Always supplement with official NCSBN practice materials.

---

## 🙏 With Thanks

Special thanks to **Mrs. Sandra Brown**, whose clinical review caught a set of
questions whose answers had gone out of date as practice guidelines changed —
including three keyed answers that were flat wrong. Seventeen questions are
better because of her. Details in [ACKNOWLEDGMENTS.md](ACKNOWLEDGMENTS.md).

---

## 💙 A Note

This was built by someone who watched a nursing student grind through clinicals, pharmacology, care plans, and enough pathophysiology to make anyone's head spin — and still show up with a smile.

Peyton, you did it. You are an **incredible** ICU nurse, and the patients who get you are lucky. 💙

---

*"The NCLEX tests your ability to make life-or-death decisions while sleep-deprived. Welcome to nursing!"*

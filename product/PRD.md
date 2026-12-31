# PRD: Personal Training Log for CrossFit Athletes

**Status:** v0.3 · working prototype · **Updated:** 2026-12-31
**Project type:** an end-to-end product management exercise (research, requirements, design, build, measurement), done in collaboration with AI.

> **In one line:** a fast, simple data-entry tool for the athlete. Log every part of a workout in a few taps and see progress in charts over time. Everything else waits for Phase 2.

---

## 1. Problem and customer

CrossFit athletes get the workout and the score from their box's app, but their personal history stays scattered. About 10 of the 24 feedbacks studied describe a separate personal system next to the box app: notes, Notion, a spreadsheet or a paid app. The reasons:

- History is tied to one box and can be lost when switching boxes.
- Strength tracking and WOD tracking live in separate tools.
- Details that matter to the athlete (set splits, double-under counts in an EMOM, pacing) don't fit in the box app.
- Some athletes prefer to track only benchmarks, main lifts and personal records.

**The opportunity:** a personal layer that sits next to any box app, with a single searchable history.

| | |
|---|---|
| **Customer** | The athlete, not the box. No box management, coaching tools or payments. |
| **Primary user** | Trains 3 to 5 times a week, cares about PRs and benchmarks, and already keeps their own notes. |
| **Secondary user** | Home or independent athletes, and athletes who move between boxes. |

---

## 2. Research and evidence

The research is desk-based: 24 athlete feedbacks were analyzed, and user interviews are the planned next step to validate the assumptions. Every requirement is tagged with an evidence level:

| Level | Meaning |
|---|---|
| **A** | Supported by the 24 Reddit feedbacks studied |
| **B** | Appears only in AI-generated summaries, not verified |
| **C** | Vendor content or speculation, not a user voice |

**What was studied:** 24 athlete feedbacks from Reddit, analyzed manually and classified by theme. To round out the picture, two AI-generated summaries, app store listings, one Substack post and one forum thread were reviewed as well.

**Recurring themes** (manual count, a directional signal rather than a statistical measure; two feedbacks by app builders were excluded):

| Theme | Feedbacks out of 24 |
|---|---|
| A personal layer next to the box app | ~10 |
| Retrieving history ("what did I do last time") and search | ~5 |
| Data portability between boxes | 5 |
| Simple interface vs. depth of data | BTWB deep (7), SugarWOD simple (5), interface complaints (3) |
| Selective tracking (benchmarks, main lifts, PRs only) | 4 |
| Strength and WODs in one tool | 4 |
| Calculating weights and percentages from a PR | 3 |
| Saving and repeating a personal WOD | 3 |

---

## 3. Goals and success metrics

The MVP succeeds if an athlete logs a full workout quickly, comes back to log again, and sees progress. Targets are proposals to test, not findings.

| Goal | Metric | Proposed target |
|---|---|---|
| Entry fast enough to do mid-workout | Median time to log a set | Up to 10 seconds |
| | Median time to log a metcon result | Up to 30 seconds |
| Auto-fill saves typing | Share of workouts created from a photo and approved without major edits | Set a baseline in the first test |
| History is actually used | Share of weekly users who open a movement chart or history | Set a baseline in the first test |
| Users stay | Week-4 retention | Set after the first pilot group |

---

## 4. Phase 1 (MVP): fast entry and progress charts

### Design principles

- **Simple, accessible interface:** one entry screen, large buttons, one-handed use, up to 3 taps to log a set (proposed target).
- **Frictionless entry:** defaults are the values from the last time the same movement was done, so the athlete only changes what changed.
- **Every step is skippable:** the athlete logs only what matters to them.
- **The athlete is the customer.**
- **Minimalism:** thin typography, a neutral palette, and a single accent color reserved for PRs.

### Workout structure

A workout is a date and a sequence of blocks. Each block is one of two types:

- **Skill or strength block:** movement, sets and reps, with optional weight.
- **Metcon block:** a result (time, rounds and reps, max reps, or heaviest set) and a level marker.

### MVP requirements and status

✅ built · 🟡 partial · ⬜ not yet

| # | Requirement | Priority | Evidence | Status |
|---|---|---|---|---|
| 1 | Log a skill or strength block: movement, sets, reps, optional weight | Must | Product decision, A | ✅ |
| 2 | Log a metcon block: time or rounds and reps, level marker | Must | Product decision, A (partial) | ✅ |
| 3 | Defaults from last time, 2.5 kg steps, kg/lb switch | Must | Design proposal, C | 🟡 no lb |
| 4 | Auto-fill the workout from a photo of the board or a screenshot of the box app: the user approves and enters only numbers | Must (see Risks) | Product decision, C | 🟡 works, accuracy not yet measured |
| 5 | Movement library with variations, and adding your own movement | Must | A | 🟡 no aliases |
| 6 | Free-text note per block | Nice to have | A | ⬜ |
| 7 | History and search by movement, including movements done inside a metcon | Must | A | ✅ |
| 8 | Progress chart per movement, and for repeating metcons: the result of each attempt | Must | Product decision, B | ✅ |
| 9 | Automatic personal record (PR) detection, shown in the chart | Must | A | ✅ |
| 10 | Export and import of data, so it stays the athlete's | Nice to have | A | 🟡 JSON backup (Google Drive or file), no CSV |

### User stories

1. **As an athlete mid-workout,** I log a set with last time's values already filled in, so I only change what changed. *Acceptance:* logging a set takes up to 10 seconds.
2. **As an athlete who photographs the board,** I get a workout split into blocks and only enter the numbers. *Acceptance:* any misrecognized movement can be corrected before saving.
3. **As an athlete before a 1RM day,** I open a deadlift history and chart and see every session by date. *Acceptance:* results include sets logged inside a metcon.

### Data model: movements and variations

Every result is stored against the exact movement performed, and movements are grouped into families. The structure is based on 11 real workouts collected.

- **Parent movement and variation:** Deadlift is a parent movement and Banded Deadlift is a variation of it. The same applies to Bench Press and Narrow Grip Bench Press, and to Snatch and Power Snatch.
- **PRs don't mix:** a weight on a variation doesn't change the PR of the parent movement. The chart can show a single movement or the whole family.
- **Block format:** Every X × N, EMOM, AMRAP, AMRAP with work and rest, For Time with a rep scheme, or rounds with a time cap.
- **Levels:** Rx, Int and Beg, with different weights.
- **Score definition:** for each metcon: time, rounds and reps, max reps, or heaviest set.
- **Weight range within a metcon:** in a workout where load increases along the way, both the starting weight and the heaviest weight are stored, and the chart shows both.

---

## 5. Phase 2

Phase 2 starts only after the MVP proves repeat use: pilot users keep logging workouts for 4 weeks and open the charts (proposed condition). Ordered by strength of evidence:

| # | Capability | Evidence |
|---|---|---|
| 1 | Import history from CSV or other apps | A |
| 2 | Percentage and working-weight calculator from a saved max (1, 3, 5 or 10 reps) | A |
| 3 | Save and repeat a personal WOD, a benchmark library, and comparing attempts | A |
| 4 | Weekly and monthly workout views | A |
| 5 | Sharing with friends, with separate privacy per box | A |
| 6 | Offline mode | B |
| 7 | Watch and heart-rate integration | A (partial) |
| 8 | AI weakness analysis and recommendations | B |
| 9 | Video and technique | B |
| 10 | Built-in timers | C |

See also the [Roadmap](roadmap.png).

---

## 6. Out of scope and risks

**Out of scope** (including Phase 2, unless decided otherwise): box management (billing, class sign-up, coach tools), programming and workout generators, leaderboards and a social feed as a core product, video analysis, nutrition and macro tracking.

**Risks and open questions**

- **Double entry.** The biggest risk: if the product adds work on top of the box app, people will stop using it. Mitigations: defaults, photo auto-fill and easy export.
- **Photo auto-fill.** Accuracy, cost and privacy of images haven't been systematically tested, and board formats vary between boxes. So the user always approves before saving. Screenshots contain only the plan, with no weights or results, so recognition fills in the structure and the numbers are entered manually.
- **Box app export options.** It is unknown whether SugarWOD, Wodify or BTWB allow export or an API, which determines whether import is possible.
- **Crowded market.** BTWB, SugarWOD, Wodify, Hevy and Strong (strength only), PRzilla and Wodwell. Products presented by their own builders are not user voices.
- **Pricing.** The claim that users are tired of subscriptions is an unverified guess.
- **Platform.** Currently a mobile-friendly web app. A native app decision is deferred.
- **Research depth.** The evidence comes from desk research. Next step: validate the assumptions with athlete interviews and a pilot group before committing to Phase 2.

---

## 7. Decision log

| Topic | Decision |
|---|---|
| Customer | The athlete, not box management |
| Photo recognition | Required in the MVP, with user approval before saving |
| Variations | Parent movement plus variations, PRs per exact movement, optional family view in the chart |
| AMRAP | The score is number of rounds (plus reps) |
| Complex (e.g. Clean + Front Squat + Jerk) | Each lift counts toward every component at the same weight |
| Weight range | Starting and heaviest weight are both stored, and the chart shows both |
| Full validation (dating feedbacks, checking app export, testing requirements on Reddit) | Deliberately postponed: this is an experiment, and moving to a prototype is faster |
| Platform | Responsive web, single file, local browser storage, backup to Google Drive or a file |

---

## 8. Next steps

1. Measure recognition accuracy across all workout screenshots against approved data, per field: date, strength block, metcon, score type.
2. A "review and approve" screen tuned to the recurring errors.
3. Automated tests for PR calculation and complexes.
4. Athlete interviews and a pilot group, and measuring the success metrics.

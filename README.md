# CrossFit Log

A mobile web app (Hebrew UI, right-to-left) where an athlete logs their workouts and sees progress over time: personal records, a chart per movement, and a searchable history.

This is an end-to-end product management exercise, built in collaboration with AI: user research, a PRD, design, a working prototype and measurement.

![Roadmap](product/roadmap.png)

## The problem

CrossFit athletes get the workout from their box's app, but their personal history ends up scattered across notes, spreadsheets and other apps, and it gets lost whenever they switch boxes. The customer of this product is the **athlete**, not the box.

## What was built

- **Workout recognition from a photo:** take or upload a photo of the board, Claude reads the movements, sets and metcon, and the athlete reviews and enters only the numbers.
- **Manual entry:** a single movement or a full workout, including creating, editing and deleting your own workouts.
- **Progress per movement:** a chart, automatic personal records (PRs), and a weight range within a workout (starting weight vs. heaviest).
- **Variations and complexes:** a PR counts for the exact movement performed, and a family of movements can be combined in a chart. A lift in a complex (for example Clean + Front Squat + Jerk) counts toward every component.
- **Search on every screen, dark mode, and backup and restore** to Google Drive or a file.

## Process

| Stage | Output |
|---|---|
| Research | 24 athlete feedbacks from Reddit, AI-assisted summaries and competitor review, with an evidence level (A/B/C) for every claim |
| Requirements | [PRD](product/PRD.md): problem, customer, success metrics, MVP vs. Phase 2, data model, risks and a decision log |
| Design | Screens in Figma, a minimalist look with thin type and a neutral palette |
| Build | A single-file prototype, tested in an automated browser after every change |
| Measurement | A consistency check of recognition against real workouts, and decisions based on the findings (see the PRD) |

## How AI was used

- **Research:** collecting and summarizing athlete feedback, without treating every claim as fact: AI-generated summaries were tagged with a lower evidence level.
- **Product:** drafting the PRD, splitting MVP from Phase 2 and proposing success metrics.
- **Engineering:** building the prototype and automated browser tests.
- **Inside the product:** photo recognition, with a review-and-approve step before anything is saved.

## Running it

**Online:** the app is available on GitHub Pages (link at the top of the repository). **Locally:** open `index.html` in a browser. Everything is in one file with no install, and data is stored only in the browser's localStorage.

| Capability | Outside Claude | Inside Claude (as an Artifact) |
|---|---|---|
| Manual entry, progress, search | ✅ | ✅ |
| Workout recognition from a photo | ✅ with a personal Anthropic API key, stored only in your browser and sent only to Anthropic | ✅ no key needed |
| Backup and restore | ✅ to a JSON file, or by copying text | ✅ also to Google Drive |

The workouts that ship with the code are samples. Personal data and screenshots are not part of the repository.

> **Security:** the app runs entirely in the browser, so there is no server and no shared key. Create a dedicated key with a low spending cap. Visitors without a key can use manual entry.

## Repository layout

```
index.html           the app
product/PRD.md       product requirements document
product/roadmap.png  roadmap
```

## Status and next steps

The prototype works and is in daily use by its creator. Recognition accuracy has not yet been measured systematically, which is the next step. Details in the [Roadmap](product/roadmap.png) and the [PRD](product/PRD.md).

# Contributing

Thank you for helping build a clear, honest AI education channel. This repo is the production system—treat accuracy, tone, and viewer trust as non-negotiable.

## Before you change anything

1. Read [`README.md`](README.md) and [`docs/editorial-principles.md`](docs/editorial-principles.md).
2. Check [`docs/naming-conventions.md`](docs/naming-conventions.md) for folder and file names.
3. Prefer editing the relevant episode folder or template rather than inventing a parallel process.
4. Do not overwrite useful episode research or scripts without reviewing them first.

## What belongs where

| Change type | Location |
|-------------|----------|
| Channel positioning, voice, ethics, workflows | `docs/` |
| Season plans, calendar, backlog | `planning/` |
| Blank reusable forms | `templates/` |
| A specific video | `episodes/NNN-slug/` |
| Brand files, diagrams, media | `assets/` |
| Retired content | `archive/` |

## Episode contributions

Every episode folder should eventually contain:

```text
brief.md
research.md
sources.md
script.md
visual-plan.md
thumbnail-and-title.md
publishing-package.md
shorts.md
production-checklist.md
```

Rules:

- Fill `brief.md` before polishing the script.
- Record evidence in `sources.md` for claim-bearing statements.
- Mark outdated-risk claims explicitly.
- Keep status values consistent with the README status table.
- Link related planning entries when you add or retire an idea.

## Editorial and ethics gates

Do not merge or publish content that:

- Promises guaranteed income or “set and forget” wealth
- Presents AI as conscious, magical, or infallible
- Replaces medical, legal, or licensed financial advice with chatbot output
- Uses marketing pages as independent proof of capability
- Uses fear or hype as the primary hook
- Skips limitations and human responsibility

## Fact-checking

Follow [`docs/fact-checking-standard.md`](docs/fact-checking-standard.md).

Minimum for claim-heavy episodes:

- Primary or official sources preferred
- Publication date and access date recorded
- Facts separated from interpretation
- Material contradictions noted

## Pull request expectations

When proposing changes via PR (or equivalent review):

1. State what changed and why in viewer terms when possible.
2. List episode numbers affected.
3. Confirm internal Markdown links still work.
4. Note any assumptions you introduced.
5. Update [`planning/content-calendar.md`](planning/content-calendar.md) if status or schedule moved.
6. Add a line to [`CHANGELOG.md`](CHANGELOG.md) under `[Unreleased]` for structural or standards changes.

## Commits

Use clear, present-tense messages focused on why:

- `Add episode 006 brief for privacy basics`
- `Tighten fact-checking standard for product demos`
- `Mark episode 003 ready-to-record`

Do not commit secrets, raw private footage dumps, or unlicensed music.

## Questions

Capture recurring audience questions in [`planning/audience-questions.md`](planning/audience-questions.md). Capture early idea sparks in [`planning/idea-backlog.md`](planning/idea-backlog.md) before they become episode numbers.

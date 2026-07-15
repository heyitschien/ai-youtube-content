# AI YouTube Content

**AI explained for real life—without hype, fear, or unnecessary technical language.**

This repository is the source of truth for a YouTube channel that helps ordinary people understand and use artificial intelligence responsibly. It holds strategy, standards, episode packages, templates, and assets so the channel can grow cleanly past 100 videos.

## Channel mission

Help friends, family, workers, parents, students, job seekers, creators, and small-business owners move from confusion to practical, ethical use of AI.

Viewer progression the channel is designed to support:

```text
Confusion
→ Understanding
→ Practical experimentation
→ Responsible use
→ Real personal or business leverage
```

## Intended audience

People who hear about AI constantly but still need clear answers to:

- What AI actually is
- What sits underneath a chatbot
- What AI can really do—and cannot reliably do
- How AI can help with everyday problems, learning, work, income, health preparation, and business operations
- How to stay ethical, private, and scam-resistant

We respect beginners. We do not talk down to them. We do not pretend expertise where professionals (doctors, lawyers, licensed financial advisors) belong.

## Content pillars

| # | Pillar | Purpose |
|---|--------|---------|
| 1 | AI foundations | Clear mental models of what AI is and how it works at a useful level |
| 2 | AI capabilities and limitations | Honest boundaries: impressive, incomplete, and unsafe uses |
| 3 | AI for everyday life | Parenting, home, learning, communication, and daily decisions |
| 4 | AI for work, careers, and income | Job search, skills, productivity—without guaranteed-income claims |
| 5 | AI for small businesses | Operations, marketing drafts, customer care—with human oversight |
| 6 | AI tools and workflows | Repeatable methods, not endless product lists |
| 7 | AI ethics, privacy, and human responsibility | Consent, bias, accountability, and safety |
| 8 | Future opportunities without speculative hype | Trends grounded in evidence, labeled as uncertain when needed |

Full definitions live in [`planning/content-pillars.md`](planning/content-pillars.md).

## Repository map

```text
ai-youtube-content/
├── README.md                 # You are here
├── CHANGELOG.md              # Notable repo and channel-system changes
├── CONTRIBUTING.md           # How to propose and ship content changes
├── docs/                     # Strategy, voice, ethics, workflows, naming
├── planning/                 # Pillars, seasons, calendar, backlog, questions
├── templates/                # Blank production templates for every episode
├── episodes/                 # One folder per episode (NNN-slug/)
├── assets/                   # Brand, thumbnails, diagrams, media by type
└── archive/                  # Retired episodes, superseded drafts, old assets
```

## Episode workflow

Every episode follows the same path:

1. **Brief** — central question, audience pain, pillar, success criteria
2. **Research** — claims, sources, contradictions, outdated-risk flags
3. **Script** — spoken draft (~900–1,150 words for 6–8 minutes)
4. **Visual plan** — metaphors, diagrams, on-screen text, b-roll cues
5. **Thumbnail & title** — options that match voice standards
6. **Shorts** — clip candidates extracted from the long-form arc
7. **Publishing package** — description, chapters, tags, pins, CTA
8. **Production checklist** — record → edit → review → publish gates

Statuses used in episode folders and the calendar:

| Status | Meaning |
|--------|---------|
| `draft` | Brief and/or early script exist; research incomplete |
| `researched` | Claims checked; `sources.md` filled; contradictions noted |
| `ready-to-record` | Script, visuals, thumbnail options, and checklist approved |
| `recorded` | Picture and/or audio captured; edit not finished |
| `edited` | Final cut ready; publishing package complete |
| `published` | Live on YouTube; URL and publish date recorded |

## First five episodes (Season 01 foundation)

| Episode | Folder | Pillar focus | Status |
|---------|--------|--------------|--------|
| 001 | [`episodes/001-what-ai-actually-is/`](episodes/001-what-ai-actually-is/) | Foundations | `draft` |
| 002 | [`episodes/002-what-ai-can-really-do/`](episodes/002-what-ai-can-really-do/) | Capabilities & limitations | `draft` |
| 003 | [`episodes/003-ai-for-everyday-life/`](episodes/003-ai-for-everyday-life/) | Everyday life | `draft` |
| 004 | [`episodes/004-ai-for-income-and-careers/`](episodes/004-ai-for-income-and-careers/) | Work, careers, income | `draft` |
| 005 | [`episodes/005-ai-for-small-business/`](episodes/005-ai-for-small-business/) | Small business | `draft` |

Season context: [`planning/season-01-roadmap.md`](planning/season-01-roadmap.md).

## Quality standards

Every video must:

- Start with a human problem, not a technical definition
- Use familiar examples and visual metaphors
- Separate facts from predictions; demos from proven results
- Avoid AI-as-conscious or magical framing
- Avoid guaranteed income and expert-replacement claims
- Name risks and limitations clearly
- End with one practical next step
- Keep human judgment and accountability in the frame

Long-form target: **6–8 minutes**, about **900–1,150 spoken words**, one central question.

Core standards:

- [`docs/editorial-principles.md`](docs/editorial-principles.md)
- [`docs/voice-and-tone.md`](docs/voice-and-tone.md)
- [`docs/visual-language.md`](docs/visual-language.md)
- [`docs/fact-checking-standard.md`](docs/fact-checking-standard.md)
- [`docs/ethical-ai-standard.md`](docs/ethical-ai-standard.md)

## Add a new episode

1. Choose the next free number (zero-padded to three digits) and a short kebab-case slug. See [`docs/naming-conventions.md`](docs/naming-conventions.md).
2. Create `episodes/NNN-slug/`.
3. Copy every file from [`templates/`](templates/) into that folder using the episode file names below:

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

4. Fill the brief first. Add the episode to [`planning/content-calendar.md`](planning/content-calendar.md).
5. Research before writing final claims. Keep evidence in `sources.md`.
6. Move status forward only when the matching gates in the production checklist are met.

Scaling note: episode numbers may grow to `100+`. Folder naming `NNN-slug` (or `NNNN-slug` only if you later exceed 999) keeps sort order stable. Do not reuse numbers.

## Key docs

| Doc | Role |
|-----|------|
| [`docs/channel-strategy.md`](docs/channel-strategy.md) | Positioning and goals |
| [`docs/audience.md`](docs/audience.md) | Who we serve |
| [`docs/production-workflow.md`](docs/production-workflow.md) | Make the video |
| [`docs/publishing-workflow.md`](docs/publishing-workflow.md) | Ship the video |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | Collaboration rules |

## Assumptions

Documented for transparency; revise when reality changes:

1. **Greenfield channel** — no prior episode archive; Season 01 starts at 001.
2. **English primary** — default scripts and metadata are in English.
3. **Solo or small team** — workflows assume one host/editor can run end-to-end; roles expand later.
4. **YouTube-first** — packaging targets YouTube; other platforms may reuse assets later.
5. **Evidence over speed** — delayed publish is preferred over unverified claims.

## License note

Episode scripts and original channel docs in this repo are intended for channel production use. Third-party assets under `assets/` must carry their own licenses and attribution in episode `sources.md` or asset READMEs when added.

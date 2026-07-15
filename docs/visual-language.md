# Visual language

## Design intent

Make complex technology **visual, understandable, practical, honest, and empowering**. Favor clear diagrams over futuristic spectacle.

Avoid unnecessary neon cyber aesthetics unless a specific metaphor truly needs them.

## Core visual system

Repeatable building blocks:

| Element | Use |
|---------|-----|
| Household metaphors | Kitchen tables, toolboxes, libraries, conveyors |
| Work / business examples | Inboxes, calendars, invoices, storefronts |
| Animated diagrams | Simple motion that explains relationships |
| Before / after workflows | Split screens with the same task |
| Labeled boxes and arrows | Process steps, data flows |
| Human vs machine responsibility maps | Who decides, who drafts, who verifies |
| Large readable on-screen text | Key terms, one idea at a time |
| Relatable casts | Parents, workers, students, creators, local businesses |

## Canonical metaphors

Use these consistently across episodes so viewers build a shared vocabulary:

| Concept | Metaphor |
|---------|----------|
| AI model | A compressed library of learned patterns |
| Chatbot | The conversation window—not the whole intelligence system |
| Tokens | Small pieces of language |
| Context window | A temporary worktable with limited space |
| Tools / plugins | External hands the model can use |
| Human review | Steering wheel and brakes |
| Automation | A conveyor belt that still needs inspection |
| Hallucination | A fluent wrong answer written in confident handwriting |
| Training data | Ingredients that shaped the recipe (imperfect kitchen) |
| Fine-tuning / instructions | A recipe card clipped to the model’s apron |

## Layout patterns

### Split comparison

Left: task without AI. Right: same task with AI assistance + human check. Always show the human check step.

### Responsibility map

Three columns: **Machine suggests** · **Human decides** · **Shared notes**. Color-code consistently per episode.

### Zoom from chat to system

Start on the chatbot UI, then pull back to reveal model, tools, and limits underneath.

### Worktable metaphor (context)

Show papers piling onto a table; when the table is full, older papers fall off—illustrating context limits.

## Typography and readability

- Prefer large sans titles on screen; avoid tiny footnotes in motion.
- One new term on screen at a time when possible.
- High contrast text over busy backgrounds; use solid panels behind words.
- Caption-safe margins for mobile watchers.

## Motion principles

- Motion should clarify relationships, not decorate.
- Use 2–3 intentional motions per long-form piece (e.g., table fill, conveyor, pull-back).
- Avoid rapid zooms, glitches, and alarmist red flashes.

## Color guidance (starter)

Keep a calm, practical palette when brand assets are added under `assets/brand/`:

- Backgrounds: warm neutrals or soft cools that read clearly on YouTube
- Accent: one reliable color for “AI suggestion”
- Caution: muted amber for risks—not emergency red by default
- Human decision: a distinct second accent

Document final hex values in `assets/brand/` when locked.

## Thumbnail visual rules

- One face or one clear metaphor object
- Max 3–5 short words on image
- Match the episode’s actual explanation metaphor when possible
- No fake system alerts, skulls, or “danger” sirens unless the topic is safety and still stays calm

## Asset storage

| Asset type | Path |
|------------|------|
| Brand kit | [`../assets/brand/`](../assets/brand/) |
| Thumbnails | [`../assets/thumbnails/`](../assets/thumbnails/) |
| Diagrams | [`../assets/diagrams/`](../assets/diagrams/) |
| Screenshots | [`../assets/screenshots/`](../assets/screenshots/) |
| B-roll | [`../assets/b-roll/`](../assets/b-roll/) |
| Music | [`../assets/music/`](../assets/music/) |
| Sound effects | [`../assets/sound-effects/`](../assets/sound-effects/) |

Name assets using [`naming-conventions.md`](naming-conventions.md).

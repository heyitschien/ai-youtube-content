# Naming conventions

Consistent names keep a 100+ episode library sortable and searchable.

## Episodes

### Folder names

Pattern:

```text
NNN-short-kebab-slug
```

Examples:

- `001-what-ai-actually-is`
- `014-privacy-basics-for-chatbots`
- `100-automation-with-human-checks`

Rules:

- `NNN` is a zero-padded integer (001, 002, … 099, 100…).
- If the library exceeds 999 videos, switch new folders to `NNNN-slug` and document the cutover in `CHANGELOG.md`.
- Slugs are lowercase kebab-case, ASCII, max ~48 characters.
- Slugs describe the viewer promise, not clickbait.
- Never reuse an episode number. Cancelled ideas keep their number only if filming started; otherwise return the idea to the backlog and leave the number unused or mark the folder as cancelled in the brief.

### Episode files

Always use these exact names inside each episode folder:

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

### Status spelling

Use lowercase kebab-case status tokens:

`draft` · `researched` · `ready-to-record` · `recorded` · `edited` · `published`

## Assets

### Directories

Keep media types in:

```text
assets/brand/
assets/thumbnails/
assets/diagrams/
assets/screenshots/
assets/b-roll/
assets/music/
assets/sound-effects/
```

### Asset file names

Pattern:

```text
NNN-descriptor-variant.ext
```

Examples:

- `001-thumbnail-a.png`
- `001-diagram-compressed-library.svg`
- `003-screenshot-homework-boundaries.png`

Rules:

- Prefix with episode number when episode-specific.
- Brand-wide assets use `brand-` instead of `NNN-` (e.g., `brand-logo-primary.svg`).
- Prefer lossless or high-quality sources for diagrams; compress exports separately if needed.
- Include license notes in a sibling `*.license.md` or in episode `sources.md` when required.

## Planning entries

- Idea IDs in the backlog: `IDEA-001`, `IDEA-002`, …
- Audience questions: `Q-001`, `Q-002`, …
- Seasons: `season-01`, `season-02` in filenames (`season-01-roadmap.md`)

## Branches and commits (recommended)

- Feature work for the content system: `feat/...`
- Episode drafting: `episode/NNN-short-slug`
- Fixes to standards: `docs/...`

## Archive

Retired materials move under `archive/` keeping original folder names when possible:

```text
archive/001-what-ai-actually-is-remake-2027/
```

## Link style

Prefer relative Markdown links from the current file.

| From | Example target path |
|------|---------------------|
| `docs/` file | `editorial-principles.md` |
| `episodes/NNN-slug/` file | `../../docs/editorial-principles.md` |
| `planning/` file | `../episodes/001-what-ai-actually-is/` |

Working examples from this folder: [`editorial-principles.md`](editorial-principles.md) · [`../planning/content-pillars.md`](../planning/content-pillars.md)

# Personal Knowledge Base — Structure & Philosophy

> A file system layout that works equally well for humans navigating with a mouse and AI agents navigating with code.

---

## The Problem This Solves

Most people store knowledge in one of three broken ways:

1. **The dump** — everything in one folder, searched by filename, found by luck
2. **The silo** — separate apps for work notes, personal notes, bookmarks, todos — nothing connects
3. **The perfectly labelled graveyard** — a beautiful taxonomy nobody maintains after week two

The result: you know you saved something, you can't find it, you recreate it, you have three conflicting versions, and your AI assistant hallucinates because it can't navigate the chaos either.

This structure fixes all three failure modes with a single design decision: **axis of organisation = actionability, not topic**.

---

## The Architecture

```
vault/
├── CLAUDE.md                    ← AI agent instructions (vault-wide)
├── README.md                    ← Human onboarding (this file)
│
├── 00-inbox/                    ← Everything new lands here first
├── 10-notes/                    ← Cross-area atomic notes
├── 20-mocs/                     ← Navigation maps (Maps of Content)
├── 30-projects/                 ← Active work with a deadline
│   └── {project}/
│       ├── raw/                 ← Source material (clips, PDFs, screenshots)
│       ├── wiki/                ← Distilled atomic notes
│       ├── topics/              ← Project MOC / navigation
│       └── CLAUDE.md            ← Project-specific AI instructions
├── 40-areas/                    ← Long-term life domains (no deadline)
│   └── {area}/
│       ├── raw/
│       ├── wiki/
│       ├── topics/
│       └── CLAUDE.md
├── 50-resources/                ← Reference material, externally sourced
├── 60-decisions/                ← Architecture Decision Records (ADRs)
├── 70-daily/                    ← Engineering daybook / journal
├── 80-people/                   ← CRM-light: profiles of people you interact with
└── 90-archive/                  ← Completed projects, retired areas
```

---

## Why This Order (00–90)

The numeric prefix forces a **workflow order** in any file browser, not alphabetical chaos:

```
00 → capture → 10 → synthesise → 20 → navigate → 30/40 → work → 90 → archive
```

When you open your vault, you see the inbox first (action required) and archive last (nothing to do). This is intentional.

---

## Each Layer Explained

### `00-inbox/` — The Capture Net

**Purpose:** Zero-friction capture. Everything goes here first, no decisions required.

**What goes in:** Web clips, voice notes, rough ideas, screenshots, things pasted from chat, links to read later — anything that needs processing before it becomes a note.

**The rule:** Inbox zero once per day, 5 minutes. For each item: promote to the right area, or discard. Nothing lives here permanently.

**Why it works:** Removing the "where does this go?" decision at capture time removes the #1 friction point that kills note-taking systems.

---

### `10-notes/` — Cross-Area Atomic Notes

**Purpose:** Notes that don't belong to any single area — insights that span cooking + psychology, or code patterns that apply everywhere.

**What goes in:** Atomic notes that are genuinely domain-agnostic. If a note clearly belongs to one area (cooking, fitness, trading), it goes in `40-areas/{area}/wiki/`, not here.

**The rule:** Prefer `40-areas/` over `10-notes/`. This folder should be sparse.

---

### `20-mocs/` — Maps of Content

**Purpose:** Navigation notes that link to other notes by theme — like a curated table of contents you maintain.

**What goes in:** Cross-area MOCs. For example, a "learning methods" MOC might link notes from pkm, personal-development, and neuroscience areas. Per-area MOCs live inside `40-areas/{area}/topics/`.

**Why it works:** The bigger your vault gets, the more you need navigators. A MOC is how you find a cluster of related notes without remembering exact filenames.

---

### `30-projects/` — Active Work

**Purpose:** Anything with a defined goal and an implied deadline.

**What goes in:** A new app you're building, a research paper you're writing, a course you're taking, a home renovation you're planning. Each project gets its own subfolder.

**The lifecycle:** Start here → work completes → move to `90-archive/`. A project that loses its deadline becomes an area.

**The fractal inside:**
```
30-projects/coffee-bot/
├── raw/        ← API docs, competitor screenshots, Slack exports
├── wiki/       ← Distilled notes: architecture decisions, API quirks, learnings
├── topics/     ← Project index: what's been decided, what's open
└── CLAUDE.md   ← "Here's the stack, here's the goal, here's what not to touch"
```

---

### `40-areas/` — Long-Term Life Domains

**Purpose:** Ongoing responsibilities and interests with no end date.

**What goes in:** Fitness, cooking, personal finance, a programming language you're learning, a language you speak, your health. These never "complete" — they just exist.

**Examples:** `cooking/`, `fitness/`, `spanish/`, `personal-finance/`, `software-engineering/`

**The fractal is the same as projects:**
```
40-areas/cooking/
├── raw/        ← Recipe clippings, YouTube timestamps, book pages photographed
├── wiki/       ← Distilled notes: techniques, principles, sourcing rules
├── topics/     ← Area MOC: techniques by cuisine, by method
└── CLAUDE.md   ← "This area covers X. Notes are in English. Tag taxonomy: ..."
```

**The raw/wiki split is the key insight:** Raw material is noisy, unverified, in the source's voice. Wiki notes are distilled, in your voice, verified, with a confidence rating. Never conflate the two.

---

### `50-resources/` — Reference Material

**Purpose:** Things you didn't write — books, papers, tools, documentation.

**What goes in:** Book summaries, paper abstracts, tool evaluations, API docs you've annotated. Source-first material that you reference but didn't author.

**The distinction from `raw/`:** Resources are things you'll reference repeatedly. Raw captures in projects/areas are working material for that specific context.

---

### `60-decisions/` — Architecture Decision Records

**Purpose:** A permanent log of decisions and their reasoning.

**What goes in:** "Why did I choose X over Y?" — for technology choices, life choices, system design choices. The key: record the *context* and *alternatives considered*, not just the outcome.

**Why this matters:** Six months from now you will not remember why you chose PostgreSQL over MongoDB, or why you switched gyms, or why you stopped learning piano. Without this file, you'll relitigate the same decision, usually with less information than you had at the time.

**Format:** Date + title + context + decision + consequences. 200 words is enough.

---

### `70-daily/` — The Engineering Daybook

**Purpose:** A time-stamped log of what you did, what you learned, what to migrate.

**What goes in:** One entry per day (or per significant work session). What did you actually work on? What surprised you? What should become a permanent note?

**The workflow:** Daily note is the *entry point* of your day. Open it, write your intentions. Close the day by writing what actually happened and flagging what to migrate to wiki or decisions. The daily note is where evergreen notes get born.

---

### `80-people/` — CRM-Light

**Purpose:** Profiles of people you interact with professionally or personally.

**What goes in:** One file per person. Their role, context for how you know them, notes from interactions, their preferences and constraints, backlinks to projects/decisions that involved them.

**Why it works:** Without this, every meeting restart from zero. With it, you can open a person's file the night before and remember the full context.

---

### `90-archive/` — The Done Pile

**Purpose:** Completed projects, retired areas, superseded notes.

**What goes in:** Anything that's no longer active but might be useful as a reference. Archive it — don't delete it. Storage is cheap. The ability to look at what you were thinking two years ago is priceless.

**The rule:** Never edit archived content. It's a historical record.

---

## The Fractal: `raw/` + `wiki/` + `topics/`

Every project and area uses the same three-folder internal structure. This is the most important design decision in the entire system.

### `raw/` — Source Material

Unprocessed, in the original source's voice:
- Web clips (Obsidian Web Clipper drops here)
- PDFs, screenshots, voice-to-text transcripts
- Copy-pastes from articles or documentation
- Raw interview notes

**Relationship to wiki:** Raw material is the *input*. You read it, extract the important ideas, and write them as wiki notes. Then the raw file serves as a citation trail.

### `wiki/` — Distilled Knowledge

Atomic notes in your voice, one idea per file:
- Written as statement-style titles: `sleep-deprivation-impairs-glucose-metabolism.md` not `sleep-notes.md`
- Full frontmatter (see below)
- Source cited
- Confidence rated
- Cross-linked to related notes with `[[wikilinks]]`

### `topics/` — Navigation Layer

MOC files that group wiki notes by subtopic:
- `index.md` is the area's table of contents
- Updated when you add enough notes to a new cluster
- Stays thin — it's a navigator, not content

---

## Note Format: Frontmatter Schema

Every wiki note uses this frontmatter:

```yaml
---
id: YYYYMMDD_kebab-slug-as-statement
type: atomic          # atomic | moc | adr | source | daily
tags: [domain, subtopic, method]
created: 2026-01-15
updated: 2026-01-15
status: seedling      # seedling | active | evergreen | archived
confidence: medium    # high | medium | low | speculation
source: url:https://...  # or book:Author | experience | synthesis | research
---

# Statement-Style Title (The Main Claim)

TL;DR in 1-3 sentences — the key insight, stated plainly.

## Context
Why this matters, what triggered the note.

## Substance
The actual content.

## Related
- [[note-id]] — why it's related
```

### Why Statement-Style Titles?

`sleep-deprivation-impairs-glucose-metabolism` is infinitely better than `sleep-notes` because:
- The filename *is* the claim — you understand the note without opening it
- It makes MOC annotations write themselves
- AI agents can navigate by filename alone
- You notice when two notes make the same claim (de-duplication signal)

### Why Confidence Ratings?

`confidence: low` means: plausible but unverified, do not cite as fact.
`confidence: high` means: cross-checked against primary sources.

Without this, your vault will mix half-remembered Reddit opinions with peer-reviewed evidence, and you — or your AI agent — will quote them with equal confidence.

---

## The CLAUDE.md Files: Making AI Your Navigator

Every project and area has a `CLAUDE.md` that tells AI agents how to work in that context:

```markdown
# cooking area

## Focus
Classic technique, fermentation, food science.

## Conventions
- Language: English
- Technique > recipe: prefer principle notes over single-recipe notes
- Source rigor: Escoffier / Larousse for classics; specific chefs for modern

## Tags taxonomy
- Category: mother-sauces, fermentation, meat, vegetables
- Technique: frying, blanching, glazing, plating
```

**Why this matters:** Without CLAUDE.md, every AI conversation restarts from zero. With it, the agent immediately knows the vocabulary, the standards, and where to put new information. Your vault becomes a persistent memory layer that any agent can navigate on the first query.

---

## Key Benefits

### 1. Zero Decision Cost at Capture
You never ask "where does this go?" when capturing. It goes in `00-inbox/`. The decision happens at processing time, once, not at capture time, every time.

### 2. One Source of Truth
Every topic has exactly one home. Cooking principles live in `40-areas/cooking/wiki/`. There's no "did I put this in projects or areas?" uncertainty.

### 3. Works at Any Scale
The same structure works with 50 notes or 5,000. The fractal pattern (raw/wiki/topics) scales within each area without restructuring the vault.

### 4. AI-Ready by Design
The combination of:
- Predictable folder structure
- Statement-style filenames
- Mandatory frontmatter (confidence, source, tags)
- CLAUDE.md navigation files

...means any LLM agent can traverse your vault, find relevant notes, assess their reliability, and add new notes in the right place — without asking you where things go.

### 5. You Know What You Know
The wiki layer is your verified knowledge. The raw layer is your captured-but-unprocessed material. The confidence field tells you which claims are solid. You can answer "what do I actually know about X?" with a grep command.

### 6. Decay Visibility
Every note has `updated:` and `confidence:` fields. A monthly scan of `confidence: high` notes with `updated` older than 6 months finds your stale assumptions before they mislead you (or your AI agent).

---

## Getting Started

Don't build the perfect structure upfront. Start with:

```
vault/
├── 00-inbox/
├── 40-areas/
│   └── {your-main-topic}/
│       ├── wiki/
│       └── topics/
├── 60-decisions/
└── 70-daily/
```

Add folders when the absence of them starts hurting. Projects folder when you have an active project. MOCs folder when you have 50+ notes on a theme. Archive folder when you have something to retire.

The single most important habit: **process the inbox every day, even if only for 5 minutes**. A vault with an empty inbox and 20 wiki notes is more valuable than a vault with 500 raw captures and no synthesis.

---

## See the Examples

- [`example-note.md`](examples/example-note.md) — what an atomic wiki note looks like
- [`example-moc.md`](examples/example-moc.md) — a Map of Content
- [`example-adr.md`](examples/example-adr.md) — an Architecture Decision Record
- [`example-area-claude.md`](examples/example-area-claude.md) — a CLAUDE.md for an area
- [`structure/`](structure/) — the full folder tree with placeholder files

---

*Built on: PARA (Tiago Forte) × Zettelkasten (Niklas Luhmann) × Karpathy LLM Wiki pattern × Matuschak Evergreen Notes*

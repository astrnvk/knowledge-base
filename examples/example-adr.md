---
id: 20260601_adr-chose-obsidian-over-notion-for-personal-vault
type: adr
tags: [pkm, decision, tooling, obsidian, notion]
created: 2026-06-01
updated: 2026-06-01
status: active
confidence: high
source: experience
---

# ADR: Chose Obsidian (local Markdown) over Notion for personal knowledge base

**Date:** 2026-06-01
**Status:** Decided

---

## Context

I need a personal knowledge base that:
1. I can use indefinitely without vendor lock-in
2. Works with AI coding assistants (Claude Code, Cursor) via filesystem access
3. Is searchable, linkable, and maintainable at 1,000+ notes
4. Doesn't require internet access
5. Is version-controllable with git

I evaluated Notion, Obsidian, Logseq, and a plain folder of Markdown files.

---

## Decision

**Obsidian with local Markdown files, synced via git.**

---

## Alternatives Considered

### Notion
- ✅ Great UI, collaboration, databases
- ❌ Proprietary format — export is lossy HTML/Markdown
- ❌ No filesystem access for AI agents
- ❌ Requires internet; offline mode is unreliable
- ❌ API exists but is rate-limited and requires OAuth

### Logseq
- ✅ Local-first, Markdown-based, outline model
- ✅ Good bi-directional links
- ❌ Outliner paradigm doesn't suit atomic note style
- ❌ Smaller ecosystem than Obsidian
- ❌ Mobile app less polished

### Plain Markdown folder (no app)
- ✅ Maximum portability, no app dependency
- ✅ Git-native
- ❌ No graph view, no backlinks sidebar
- ❌ No plugin ecosystem (Dataview, Templater)
- ❌ No quick switcher or fuzzy search across vault

### Obsidian
- ✅ Local plain Markdown — portable to any editor forever
- ✅ AI agents (Claude Code, Cursor) can read/write files directly via filesystem
- ✅ Dataview plugin: query notes by frontmatter like a database
- ✅ Templater plugin: enforce frontmatter schema on every new note
- ✅ Graph view: visualise link density (useful for identifying orphan notes)
- ✅ Works fully offline
- ✅ Free for personal use
- ⚠️ Sync requires Obsidian Sync ($8/mo) or git setup (free but manual on mobile)

---

## Consequences

**Positive:**
- Notes are plain `.md` files — readable in any editor, version-controlled with git, never owned by a company
- AI agents can traverse the vault with `Glob` and `Read` — no API needed
- CLAUDE.md files work natively (Claude Code reads them automatically)
- Migration cost to any future tool is near zero

**Negative:**
- Mobile sync requires manual git setup or paid Obsidian Sync
- Collaboration is difficult (git merge conflicts on Markdown)
- No built-in database views without Dataview plugin

**What I gave up:**
- Notion's database tables for structured data (replaced with Dataview queries over frontmatter)
- Notion's web clipper (replaced with Obsidian Web Clipper → saves to `00-inbox/raw/`)

---

## Revisit Trigger

If AI tooling shifts to requiring database-backed vaults (e.g., vector embeddings become standard), or if a Notion-like tool emerges with local-first storage and filesystem access.

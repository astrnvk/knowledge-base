# cooking area — AI Agent Instructions

> This file tells AI agents (Claude Code, Cursor, Gemini CLI) how to work in this area.
> It is loaded automatically when an agent opens a file in this directory.

---

## Area Purpose

Personal cooking knowledge base. Mix of classical technique (French, Japanese), food science, equipment, and sourcing. Not a recipe collection — principle-first, technique-first.

**Not in scope:** restaurant recommendations, meal planning for others, dietary tracking.

---

## Folder Map

| Folder | Contents | Agent Behaviour |
|--------|----------|-----------------|
| `raw/` | Web clips, recipe clippings, photographed book pages | Read for reference only. Do NOT edit. |
| `wiki/` | Distilled atomic notes | Read and write here. One note per concept. |
| `topics/` | Area MOC and subtopic navigators | Update when adding 5+ notes to a new cluster. |

---

## Note Conventions

- **Language:** English only. No mixed-language notes.
- **Style:** Technique and principle over recipe. "How does emulsification work?" not "Hollandaise recipe"
- **Titles:** Statement-style. `maillard-reaction-requires-dry-surface-not-just-high-heat` not `maillard-notes`
- **Source rigor:** Classic technique → cite Escoffier, Larousse, or McGee. Modern → cite specific chef/book (Kenji López-Alt, Heston Blumenthal). Personal experience → `source: experience, confidence: medium`

---

## Tag Taxonomy

**Category (first tag — always present):** `cooking`

**Method:** `frying`, `blanching`, `braising`, `roasting`, `fermentation`, `sous-vide`, `emulsification`

**Ingredient type:** `meat`, `fish`, `vegetables`, `dairy`, `eggs`, `grains`, `coffee`

**Cuisine:** `french`, `japanese`, `italian`, `korean`, `chinese`

**Skill level:** `fundamental`, `intermediate`, `advanced`

---

## Confidence Conventions

| Level | Meaning in cooking context |
|-------|---------------------------|
| `high` | Technique verified by practice + primary source (book or tested recipe) |
| `medium` | Understood theoretically, tested once or twice |
| `low` | Heard or read, not tested personally |
| `speculation` | Hypothesis based on food science reasoning, untested |

---

## When Asked to Add a Note

1. Check `wiki/` for an existing note on the topic first — prefer updating over creating
2. Verify: does the title make a specific claim? ("X causes Y" format)
3. Add `source:` — even `source: experience` is acceptable, but mark confidence accordingly
4. Cross-link to at least 2 existing notes in the `Related` section
5. If 5+ notes now exist on a subtopic not in the MOC, update `topics/index.md`

---

## When Asked to Recall

1. Search `wiki/` by filename first (most notes are discoverable by slug)
2. Then search by `tags:` frontmatter
3. Then full-text grep
4. Cite the specific note ID in any answer
5. If `confidence: low`, flag it explicitly — do not present as settled fact

---

## Forbidden

- Do NOT create recipe-only notes (technique context required)
- Do NOT delete notes without confirmation
- Do NOT modify `created` frontmatter field
- Do NOT create a note that duplicates an existing one — update instead

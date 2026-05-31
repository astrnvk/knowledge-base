---
id: 20260601_chose-sqlite-over-postgres
type: adr
tags: [decision, database, coffee-bot]
created: 2026-06-01
updated: 2026-06-01
status: active
---

# ADR: SQLite over PostgreSQL for coffee-bot

**Status:** Decided

Single-user bot, ~1000 rows, no concurrent writes. SQLite is zero-infra. Revisit if multi-user.

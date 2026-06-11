# Research: sources/perfetto/ui/src/base/uuid.ts

Source group: `group-007574-be96ee2cfd3b`
Grouped report: `Docs/researches/groups/group-007574-be96ee2cfd3b_research.md`

## `sources/perfetto/ui/src/base/uuid.ts`
Purpose: UUID helpers for general and SQL-safe identifiers plus short random column IDs. Important symbols: re-exported `uuidv4`, `uuidv4Sql()`, `shortUuid()`, and URL/SQL-safe `ALPHABET`. Dependencies/integration: uses external `uuid` package and `sqlNameSafe`. Risks/study notes: `shortUuid()` uses `Math.random()` rather than cryptographic randomness and only provides approximate uniqueness.

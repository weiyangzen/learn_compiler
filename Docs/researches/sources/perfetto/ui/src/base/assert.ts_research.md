# Research: sources/perfetto/ui/src/base/assert.ts

Source group: `group-007572-086cf4d966e3`
Grouped report: `Docs/researches/groups/group-007572-086cf4d966e3_research.md`

## `sources/perfetto/ui/src/base/assert.ts`
- Purpose: runtime assertion helpers that also improve TypeScript type narrowing.
- Important symbols/config: `assertExists`, `assertDefined`, `assertIsInstance`, `assertTrue`, `assertFalse`, and `assertUnreachable`.
- Dependencies/integration: zero imports; designed as foundational utilities for fail-fast validation and exhaustive union handling across the codebase.
- Risks/study notes: errors are intentionally generic unless callers pass messages; `assertDefined` treats `null` differently from `undefined`, which is called out as useful for SQL-null-heavy code paths.

# Research: sources/perfetto/ui/src/base/set_utils.ts

Source group: `group-007574-be96ee2cfd3b`
Grouped report: `Docs/researches/groups/group-007574-be96ee2cfd3b_research.md`

## `sources/perfetto/ui/src/base/set_utils.ts`
Purpose: basic set algebra helpers with small fast paths. Important symbols: `union`, `intersect`, `isSetEqual`. Integration role: general-purpose collection utilities. Risks/study notes: `union()`/`intersect()` may return one of the original input sets when the other is empty, so callers must not assume a fresh set.

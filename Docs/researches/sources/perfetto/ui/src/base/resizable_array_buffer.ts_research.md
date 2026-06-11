# Research: sources/perfetto/ui/src/base/resizable_array_buffer.ts

Source group: `group-007574-be96ee2cfd3b`
Grouped report: `Docs/researches/groups/group-007574-be96ee2cfd3b_research.md`

## `sources/perfetto/ui/src/base/resizable_array_buffer.ts`
Purpose: append-only byte buffer with explicit size/capacity management and growth strategy optimized for large payloads. Important symbols: `append`, `shrink`, `clear`, `get`, `grow`, and `assertTrue` guards. Integration role: useful for binary assembly without repeated reallocations. Risks/study notes: growth doubles until 32 MiB then grows linearly by 32 MiB; `get()` returns a view, not a copy.

# Research: sources/perfetto/ui/src/plugins/com.google.PerfettoMcp/uitools.ts

Source group: `group-007587-aad8ac484feb`
Grouped report: `Docs/researches/groups/group-007587-aad8ac484feb_research.md`

## `sources/perfetto/ui/src/plugins/com.google.PerfettoMcp/uitools.ts`
Purpose: registers UI-side tools for opening SQL views and manipulating the current timeline/selection. Key symbols: `show-perfetto-sql-view` and `show-timeline`. Dependencies/integration: depends on `ToolRegistry`, `Trace`, `QueryPagePlugin`, `Time`, and `assertTrue`. Risks/study notes: `show-timeline` checks trace bounds but not `startTime <= endTime`; invalid `BigInt` strings or bad focus arguments throw directly.

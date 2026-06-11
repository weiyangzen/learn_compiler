# Research: sources/perfetto/ui/src/plugins/com.google.PerfettoMcp/tracetools.ts

Source group: `group-007587-aad8ac484feb`
Grouped report: `Docs/researches/groups/group-007587-aad8ac484feb_research.md`

## `sources/perfetto/ui/src/plugins/com.google.PerfettoMcp/tracetools.ts`
Purpose: registers trace-analysis tools exposed to Gemini. Key symbols: `perfetto-execute-query`, `perfetto-list-android-processes`, `perfetto-list-interesting-tables`, `perfetto-list-macrobenchmark-slices`, and `perfetto-list-table-structure`. Dependencies/integration: depends on `ToolRegistry`, `Engine`, `zod`, and `runQueryForMcp()`. Risks/study notes: `perfetto-execute-query` grants broad raw-SQL access; safety is mostly advisory text plus `query.ts` row limiting, not query sandboxing.

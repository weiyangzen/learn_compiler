# Research: sources/perfetto/ui/src/plugins/com.google.PerfettoMcp/query.ts

Source group: `group-007587-aad8ac484feb`
Grouped report: `Docs/researches/groups/group-007587-aad8ac484feb_research.md`

## `sources/perfetto/ui/src/plugins/com.google.PerfettoMcp/query.ts`
Purpose: executes SQL for MCP tools and serializes `QueryResult` to JSON. Key symbols: `runQueryForMcp()` and `resultToJson()`. Dependencies/integration: used by trace tools; iterates generic columns and converts `bigint` values to `number`. Risks/study notes: converting `bigint` to `number` can lose precision for timestamps/IDs; row cap check is off-by-one because it throws only when `rows.length > 5000` before the next push.

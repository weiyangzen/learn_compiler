# Research: sources/perfetto/ui/src/components/query_table/queries.ts

Source group: `group-007576-25e6b7ae6559`
Grouped report: `Docs/researches/groups/group-007576-25e6b7ae6559_research.md`

## `sources/perfetto/ui/src/components/query_table/queries.ts`
- Purpose: helper for running arbitrary SQL and returning a table-friendly `QueryResponse` with dynamic columns and rows.
- Important symbols: `QueryResponse`, `runQueryForQueryTable()`.
- Dependencies/integration: uses `engine.tryQuery()` and generic row iteration over unknown schemas.
- Risks/study notes: despite the comment mentioning old 10k-row truncation behavior, this implementation accumulates all returned rows in memory; errors are captured in the response instead of thrown.

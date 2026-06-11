# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/sources/sql_source_unittest.ts

Source group: `group-007596-6108eb6c26ce`
Grouped report: `Docs/researches/groups/group-007596-6108eb6c26ce_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/sources/sql_source_unittest.ts`
- Purpose: validates SQL source node initialization, dependency ordering, structured-query assembly, and statement-structure policy.
- Important symbols: coverage around `secondaryInputs.portNames`, `inputNodesList` sorting, dependency alias order, and many `validateStatementStructure` edge cases via `validate()`.
- Dependencies: `SqlSourceNode`, query-builder test helpers, and a mocked `Trace`.
- Integration role: codifies allowed SQL grammar: optional leading `INCLUDE PERFETTO MODULE` statements, followed by one final `SELECT`/`WITH` query, with nested selects/comments/strings tolerated inside that final statement.
- Risks highlighted: multiple top-level statements after the final query are disallowed; tests do not cover malformed quoted strings or exotic SQL dialect edge cases, so regex sanitization remains an approximation.
- Study notes: the dependency tests show alias order is semantically important and derived from port index, not connection order.

# Research: sources/perfetto/ui/src/components/widgets/sql/table/state_unittest.ts

Source group: `group-007580-e07337bce4d5`
Grouped report: `Docs/researches/groups/group-007580-e07337bce4d5_research.md`

## `sources/perfetto/ui/src/components/widgets/sql/table/state_unittest.ts`
- Purpose: validates stateful column manipulation, sorting behavior, and generated SQL request text.
- Important symbols: uses `createFakeTraceImpl({allowQueries: true})`, `createTableColumn`, and `PerfettoSqlTypes.TIMESTAMP`; tests `addColumn`, `hideColumnAtIndex`, sort precedence fallback, and initial query generation with `LIMIT 101 OFFSET 0`.
- Dependencies/integration: implicitly exercises constructor initialization path and alias generation via `SqlTableState`.
- Risks/study notes: test name `columnManupulation` is misspelled; because fake queries are allowed but not asserted, this primarily checks in-memory state transitions rather than engine results.

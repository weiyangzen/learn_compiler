# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/structured_query_builder_unittest.ts

Source group: `group-007597-7acd75cba211`
Grouped report: `Docs/researches/groups/group-007597-7acd75cba211_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/structured_query_builder_unittest.ts`
- Purpose: tests `applyNodeColumnSelection()` behavior.
- Important symbols/configuration: mock `QueryNode` factory with `finalCols`, `createEmptyQuery()`, simple `PerfettoSqlType` fixtures.
- Dependencies: protobufs, `StructuredQueryBuilder`, `QueryNode`/`NodeType`, `ColumnInfo`, `PerfettoSqlType`.
- Integration role: pins the column-selection rule used by nodes that derive explicit select lists from `finalCols`.
- Risks/gaps: only a narrow slice of `StructuredQueryBuilder` is covered; none of the join/union/filter/time-range builders are exercised here.
- Study notes: the tests confirm that “all checked” means no explicit `selectColumns`, while unchecked columns or aliases cause explicit selection entries.

# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/structured_query_builder.ts

Source group: `group-007597-7acd75cba211`
Grouped report: `Docs/researches/groups/group-007597-7acd75cba211_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/structured_query_builder.ts`
- Purpose: central factory for constructing `PerfettoSqlStructuredQuery` protobufs for the query-builder graph.
- Important symbols: `StructuredQueryBuilder`; `QuerySource`; `extractQuery`; `extractQueryId`; builder methods like `passthrough`, `withOrderBy`, `withLimitOffset`, `withGroupBy`, `withJoin`, `withUnion`, `withAddColumnsAndExpressions`, `withFilter`, `withFilterToIntervals`, `withFilterIn`, `fromTable`, `fromSql`, `fromTimeRange`.
- Dependencies: protobuf definitions and `nextNodeId`/`QueryNode`.
- Integration role: encapsulates the repository’s reference-vs-embedding strategy so nodes can produce compatible structured queries without manually manipulating proto internals.
- Risks: many builders convert bigint/int64 values to JS `number` (`fromTimeRange`, interval filters), risking precision loss; enum lookup by string in `withGroupBy`/`withJoin` can silently yield invalid values if callers pass unexpected op strings; `withAddColumns` assumes equality-join conditions and uses non-null assertions; multi-input proto fields depend on manually created wrapper refs.
- Study notes: single-input operations usually use `innerQueryId` references; multi-input operations create reference subqueries and embed them where the proto requires full messages; `createDurFilteredRef()` injects `dur >= 0` automatically for interval-based operators.

# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/sources/slices_source.ts

Source group: `group-007596-6108eb6c26ce`
Grouped report: `Docs/researches/groups/group-007596-6108eb6c26ce_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/sources/slices_source.ts`
- Purpose: fixed source node for the `thread_or_process_slice` table/view with a curated column set and associated SQL type metadata.
- Important symbols: `SlicesSourceNode`, `slicesSourceNodeColumns(checked)`, `getStructuredQuery()` using `StructuredQueryBuilder.fromTable('thread_or_process_slice', 'slices.with_context', ...)`, and the explicit column catalog including `id`, `ts`, `dur`, process/thread identifiers, and `arg_set_id`.
- Dependencies: query-node interfaces, `columnInfoFromSqlColumn`/`newColumnInfo`, `StructuredQueryBuilder`, `SqlColumn`, and doc/detail widgets.
- Integration role: seed node for common slice analysis; exposes a stable schema without requiring runtime table lookup from `SqlModules`.
- Risks: the schema is hardcoded, so upstream stdlib/table changes must be manually mirrored here; validation is unconditional `true`, so mismatches against actual backend schema would surface only at execution time.
- Study notes: join-capable columns are annotated as `joinid`/`id`, which likely enables downstream type-aware UI such as join selectors or column type pickers.

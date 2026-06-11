# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/counter_to_intervals_node.ts

Source group: `group-007594-ed34d123c962`
Grouped report: `Docs/researches/groups/group-007594-ed34d123c962_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/counter_to_intervals_node.ts`
- Purpose: unary query-builder node that converts counter-style rows into interval-style rows, exposing `dur`, `next_value`, and `delta_value`.
- Important symbols: `CounterToIntervalsNodeAttrs` is empty/serializable; `finalCols` passes through input columns then appends three derived columns using `PerfettoSqlTypes`; `hasRequiredColumns()` requires `id`, `ts`, `track_id`, `value`; `hasDurColumn()` rejects already-interval inputs.
- Dependencies: implements `QueryNode`; uses `StructuredQueryBuilder.withCounterIntervals`, `setValidationError`, Mithril-facing `nodeDetails`/`nodeInfo`, and `loadNodeDoc`.
- Integration role: acts as a schema-transform node between upstream tables and downstream interval-aware nodes, while query generation is delegated entirely to the structured-query builder.
- Risks: `finalCols` appends derived columns even before validation, so callers must respect `validate()` to avoid duplicate/conflicting `dur`; validation checks column names only, not exact types; `clone()` reuses the same `context`, so issue/state callbacks remain shared.
- Study notes: output schema is intentionally additive, while serialized attrs remain empty; runtime behavior is driven almost entirely by input shape and builder support for `experimentalCounterIntervals`.

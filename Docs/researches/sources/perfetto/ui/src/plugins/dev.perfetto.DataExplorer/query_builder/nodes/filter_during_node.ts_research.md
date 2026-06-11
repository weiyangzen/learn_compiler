# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/filter_during_node.ts

Source group: `group-007594-ed34d123c962`
Grouped report: `Docs/researches/groups/group-007594-ed34d123c962_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/filter_during_node.ts`
- Purpose: binary interval filter node that keeps rows from a primary interval source only during intervals from one secondary source, optionally clipping `ts`/`dur` to the overlap.
- Important symbols: `FilterDuringNodeAttrs.partitionColumns` and `clipToIntervals`; `secondaryInputs` is exactly one left port; `getCommonColumnsForPartition()` finds shared non-string/non-bytes non-`id/ts/dur` columns; `cleanupPartitionColumns()` prunes stale partition settings; `getStructuredQuery()` builds `selectColumns` differently depending on clipping.
- Dependencies: uses `StructuredQueryBuilder.withFilterToIntervals`, `notifyNextNodes`, `getCommonColumns`, Mithril widgets, and `setValidationError`; schema is pass-through from `primaryInput`.
- Integration role: this is both a query node and a config-driven UI node, coordinating upstream validation, downstream schema notifications, and proto-builder requirements around select-column ordering.
- Risks: validation only checks required column names, not exact types; `cleanupPartitionColumns()` mutates attrs and logs to `console.warn`; `onPrevNodesUpdated()` always calls `notifyNextNodes()` and `m.redraw()`, so noisy graph changes may trigger expensive cascades; select-column ordering is correctness-sensitive because C++ expects clipped `ts`/`dur` first.
- Study notes: `clipToIntervals` defaults semantically to `true`, but proto emission relies on builder/default behavior rather than explicitly setting `true`.

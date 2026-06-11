# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/filter_in_node.ts

Source group: `group-007594-ed34d123c962`
Grouped report: `Docs/researches/groups/group-007594-ed34d123c962_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/filter_in_node.ts`
- Purpose: binary semi-join node that preserves primary rows whose `baseColumn` values appear in `matchColumn` from a secondary input.
- Important symbols: `FilterInNodeAttrs.baseColumn/matchColumn`; `matchValuesNode` getter over secondary port 0; `autoSuggestColumns()` picks the sole common column; `cleanupStaleColumns()` clears vanished selections; `getStructuredQuery()` delegates to `StructuredQueryBuilder.withFilterIn`.
- Dependencies: uses `getCommonColumns`, `notifyNextNodes`, `setValidationError`, Mithril widgets, and a single secondary input port named `Input`.
- Integration role: provides a general-purpose relationship filter without adding columns, sitting between upstream table-producing nodes and downstream consumers that expect original schema preservation.
- Risks: validation checks only column existence, not type compatibility between base/match columns; auto-suggestion only fires when exactly one shared column exists and will not help in ambiguous cases; `nodeDetails()` string assembly for differing column names appears terse and may render awkwardly.
- Study notes: like `FilterDuringNode`, this node couples UI-state cleanup with downstream notifications in `onPrevNodesUpdated()`, so connection changes are expected to mutate persisted attrs.

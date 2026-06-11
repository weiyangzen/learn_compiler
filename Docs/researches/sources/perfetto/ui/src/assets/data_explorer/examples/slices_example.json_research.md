# Research: sources/perfetto/ui/src/assets/data_explorer/examples/slices_example.json

Source group: `group-007572-086cf4d966e3`
Grouped report: `Docs/researches/groups/group-007572-086cf4d966e3_research.md`

## `sources/perfetto/ui/src/assets/data_explorer/examples/slices_example.json`
- Purpose: concrete example workflow combining process-name filtering on slices with a running-thread-state time filter, then aggregating by process.
- Important symbols/config: uses `filterOperator: "OR"` to match three process names, `filter_during` to intersect with `thread_state` rows where `state = "Running"`, and aggregation with `COUNT(*)` plus `SUM(dur)`.
- Dependencies/integration: exercises `simple_slices`, `table`, `filter`, `filter_during`, and `aggregation` nodes; `selectedNodeId` indicates the result node should be focused when loaded.
- Risks/study notes: process names and `track/thread_state` semantics are data-dependent, so this is a usage example rather than a stable test fixture; `partitionColumns` is omitted in `filter_during`, so semantics rely on default runtime behavior.

# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/counter_to_intervals_node_unittest.ts

Source group: `group-007594-ed34d123c962`
Grouped report: `Docs/researches/groups/group-007594-ed34d123c962_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/counter_to_intervals_node_unittest.ts`
- Purpose: unit coverage for construction, schema expansion, validation, structured-query generation, cloning, and UI metadata of `CounterToIntervalsNode`.
- Important assertions: `finalCols` must preserve input order and add exactly `dur`, `next_value`, `delta_value`; validation fails on missing `id`/`ts`/`track_id`/`value`, existing `dur`, empty inputs, or invalid upstream nodes; `getStructuredQuery()` must populate `experimentalCounterIntervals` and use upstream `innerQueryId`.
- Dependencies: relies on `createMockNodeWithStructuredQuery`, `createColumnInfo`, and `expectValidationSuccess` helpers.
- Integration role: locks the node to the proto shape expected by the structured-query layer and verifies that the node behaves as a pure pass-through plus derived schema.
- Risks/gaps: tests validate required column presence but not mistyped columns, matching the implementation gap; they also assume builder semantics for `experimentalCounterIntervals` but do not inspect lower-level SQL generation.
- Study notes: the tests make clear that attrs are meant to survive serialization trivially and that clone semantics preserve callbacks through shared context.

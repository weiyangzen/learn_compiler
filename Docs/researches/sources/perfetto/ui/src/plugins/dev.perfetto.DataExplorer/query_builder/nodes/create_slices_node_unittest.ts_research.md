# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/create_slices_node_unittest.ts

Source group: `group-007594-ed34d123c962`
Grouped report: `Docs/researches/groups/group-007594-ed34d123c962_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/create_slices_node_unittest.ts`
- Purpose: verifies constructor defaults, fixed output schema, validation rules, cloning, serialization, type-based auto-selection, and `experimentalCreateSlices` query generation.
- Important assertions: node requires exactly two sources; `finalCols` is always `[ts, dur]`; `ts_dur` mode must rewrite start/end timestamp columns to computed aliases and wrap input queries with computed `selectColumns`; cloning must drop live connections while preserving attrs.
- Dependencies: uses mock nodes/queries and helpers like `expectValidationError`, `expectValidationSuccess`, and `createMockStructuredQuery`.
- Integration role: documents the intended contract between UI configuration and query-builder output, especially the per-input mode handling and query wrapping strategy.
- Risks/gaps: tests do not enforce runtime type validation because implementation does not; they also do not cover malformed computed-expression collisions or mismatched timestamp/duration types beyond auto-selection scenarios.
- Study notes: passing `''` rather than omitting columns is the tested path for auto-selection, which matters when reading constructor defaults.

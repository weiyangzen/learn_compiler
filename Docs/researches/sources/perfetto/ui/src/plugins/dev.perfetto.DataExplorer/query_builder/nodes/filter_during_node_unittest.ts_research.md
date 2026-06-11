# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/filter_during_node_unittest.ts

Source group: `group-007594-ed34d123c962`
Grouped report: `Docs/researches/groups/group-007594-ed34d123c962_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/filter_during_node_unittest.ts`
- Purpose: covers schema passthrough, validation, partition-column maintenance, clipping-related `selectColumns`, serialization/clone behavior, and `experimentalFilterToIntervals` query shape.
- Important assertions: primary input must provide `id/ts/dur`; secondary must provide `ts/dur`; partition columns are derived from common numeric-like columns and cleaned when inputs change; when clipping is enabled, `selectColumns` must reorder `ts`/`dur` first.
- Dependencies: uses interval-specific mock helpers and a private-method test interface to reach partition helpers.
- Integration role: codifies the invisible builder contract with the C++ backend, especially around dur filtering, clip semantics, and select-column ordering.
- Risks/gaps: tests acknowledge proto-default ambiguity for `clipToIntervals`; they do not validate real backend behavior of partitioning/clipping, only the outgoing proto structure.
- Study notes: these tests complement `connections_unittest.ts` by focusing on node-local state cleanup and structured-query correctness rather than topology changes.

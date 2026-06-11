# Research: sources/perfetto/src/trace_processor/importers/proto/heap_graph_tracker_unittest.cc

Source group: `group-007514-719d75394787`
Grouped report: `Docs/researches/groups/group-007514-719d75394787_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/heap_graph_tracker_unittest.cc`
- Purpose: regression and behavior coverage for heap graph parsing, flamegraph aggregation, weak-reference traversal, native-size attribution, and type normalization utilities.
- Key symbols: tests `PopulateNativeSize`, `BuildFlamegraph`, `BuildFlamegraphWeakReferences`, parametrized `ShortestPathStabilityTest`, `NormalizeTypeName`, `NumberOfArrays`.
- Dependencies/integration: builds real `TraceProcessorContext`/`TraceStorage` stacks and asserts against persisted tables, string pool contents, and flamegraph rows.
- Risks/study notes: shortest-path stability is treated as a correctness contract; tests document ordering invariants when multiple parents compete; weak-reference handling is guarded by a bug regression case.

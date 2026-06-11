# Research: sources/perfetto/src/trace_processor/importers/memory_tracker/graph_processor_unittest.cc

Source group: `group-007511-1b2be5381232`
Grouped report: `Docs/researches/groups/group-007511-1b2be5381232_research.md`

## `sources/perfetto/src/trace_processor/importers/memory_tracker/graph_processor_unittest.cc`
Purpose: unit-tests the graph-processing algorithms and exposes internal static helpers through a `GraphProcessorTest` fixture wrapper. Important symbols: smoke test for `CreateMemoryGraph`, plus targeted tests for weak-node marking/removal, tracing-overhead injection, numeric aggregation, size/sub-size calculations, ownership coefficients, and effective size. Dependencies/integration: exercises `GlobalNodeGraph`, `RawMemoryGraphNode`, `RawProcessMemoryNode`, `MemoryGraphEdge`, and the graph-processor helper methods directly. Risks/study notes: coverage is strong on nominal arithmetic and traversal behavior, but visible tests do not probe malformed input, conflicting units, duplicate node IDs, or pathological ownership graphs.

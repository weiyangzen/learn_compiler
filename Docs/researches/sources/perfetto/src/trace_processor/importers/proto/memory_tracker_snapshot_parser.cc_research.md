# Research: sources/perfetto/src/trace_processor/importers/proto/memory_tracker_snapshot_parser.cc

Source group: `group-007514-719d75394787`
Grouped report: `Docs/researches/groups/group-007514-719d75394787_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/memory_tracker_snapshot_parser.cc`
- Purpose: decodes memory graph snapshots, aggregates raw nodes by timestamp, builds a processed graph, and emits snapshot/process/node/edge rows plus node args.
- Key symbols: `ParseMemoryTrackerSnapshot`, `ReadProtoSnapshot`, `GenerateGraph`, `EmitRows`, `EmitMemorySnapshotNodeRowsRecursively`, `EmitNode`, `GenerateGraphFromRawNodesAndEmitRows`.
- Dependencies/integration: relies on external memory-tracker graph types (`RawProcessMemoryNode`, `GraphProcessor`, `GlobalNodeGraph`) and writes `MemorySnapshot*` tables through `TraceStorage`; uses `TrackTracker` and `ArgsTracker`.
- Risks/study notes: snapshots at the same timestamp are aggregated until timestamp changes or extraction ends; root graph nodes are intentionally not emitted; shared memory is attached to a fake process with pid `0`; malformed entry payloads only increment parser-failure stats.

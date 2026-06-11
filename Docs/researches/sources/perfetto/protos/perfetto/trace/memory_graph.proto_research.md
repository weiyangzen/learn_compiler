# Research: sources/perfetto/protos/perfetto/trace/memory_graph.proto

Source group: `group-007476-df244e3ff851`
Grouped report: `Docs/researches/groups/group-007476-df244e3ff851_research.md`

## `sources/perfetto/protos/perfetto/trace/memory_graph.proto`
Schema for app-reported memory-infra graphs. `MemoryTrackerSnapshot` contains global dump metadata and repeated `ProcessSnapshot`s, each with `MemoryNode` trees, node entries, and ownership `MemoryEdge`s to prevent double-counting. Integration role is structured process memory attribution; study note is that effective-size computation depends on edge semantics like `importance` and `overridable`.

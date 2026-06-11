# Research: sources/perfetto/src/trace_processor/importers/proto/memory_tracker_snapshot_module.cc

Source group: `group-007514-719d75394787`
Grouped report: `Docs/researches/groups/group-007514-719d75394787_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/memory_tracker_snapshot_module.cc`
- Purpose: thin importer module wrapper that routes `memory_tracker_snapshot` packets into the dedicated parser and flushes parser state after extraction.
- Key symbols: constructor field registration, `ParseTracePacketData`, `OnEventsFullyExtracted`.
- Dependencies/integration: plugs `MemoryTrackerSnapshotParser` into the generic `ProtoImporterModule` lifecycle for `TracePacket::kMemoryTrackerSnapshotFieldNumber`.
- Risks/study notes: module itself is minimal; all interesting batching/graph emission semantics live in the parser.

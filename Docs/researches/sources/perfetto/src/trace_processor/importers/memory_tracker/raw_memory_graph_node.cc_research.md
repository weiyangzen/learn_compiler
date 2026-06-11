# Research: sources/perfetto/src/trace_processor/importers/memory_tracker/raw_memory_graph_node.cc

Source group: `group-007511-1b2be5381232`
Grouped report: `Docs/researches/groups/group-007511-1b2be5381232_research.md`

## `sources/perfetto/src/trace_processor/importers/memory_tracker/raw_memory_graph_node.cc`
Purpose: provides constructors and equality for raw memory-graph nodes and their entry payloads before graph normalization. Important symbols: `MemoryNodeEntry` overloads for numeric and string entries, `operator==`, and `RawMemoryGraphNode` constructors with/without moved `entries`. Dependencies/integration: feeds directly into `GraphProcessor::CollectAllocatorNodes`, which copies entries into graph nodes. Risks/study notes: there is no validation of unit strings or entry-name uniqueness here; unit interpretation is deferred to later code.

# Research: sources/perfetto/src/trace_processor/importers/memory_tracker/raw_process_memory_node.cc

Source group: `group-007511-1b2be5381232`
Grouped report: `Docs/researches/groups/group-007511-1b2be5381232_research.md`

## `sources/perfetto/src/trace_processor/importers/memory_tracker/raw_process_memory_node.cc`
Purpose: implements the move-enabled container for one process’s raw allocator nodes and raw ownership edges. Important symbols: constructor taking moved edge/node maps, move ctor/assignment defaults, destructor default, and `GetAllocatorNode`. Dependencies/integration: this is the immediate input consumed by `GraphProcessor::CreateMemoryGraph`. Risks/study notes: lookup is strictly by absolute node name; there is no visible normalization or duplicate-resolution logic in this implementation.

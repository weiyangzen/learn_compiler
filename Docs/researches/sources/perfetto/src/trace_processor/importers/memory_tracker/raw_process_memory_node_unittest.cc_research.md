# Research: sources/perfetto/src/trace_processor/importers/memory_tracker/raw_process_memory_node_unittest.cc

Source group: `group-007511-1b2be5381232`
Grouped report: `Docs/researches/groups/group-007511-1b2be5381232_research.md`

## `sources/perfetto/src/trace_processor/importers/memory_tracker/raw_process_memory_node_unittest.cc`
Purpose: tests move construction and move assignment for `RawProcessMemoryNode`. Important symbols: verifies that node maps, edge maps, and `level_of_detail` survive moves. Dependencies/integration: ensures the owning container can be shuffled around safely before graph construction. Risks/study notes: coverage is intentionally narrow; no tests exercise `GetAllocatorNode`, null lookups, or malformed maps.

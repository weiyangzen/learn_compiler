# Research: sources/perfetto/src/trace_processor/importers/common/virtual_memory_mapping.cc

Source group: `group-007505-69fa6f7d5dda`
Grouped report: `Docs/researches/groups/group-007505-69fa6f7d5dda_research.md`

## `sources/perfetto/src/trace_processor/importers/common/virtual_memory_mapping.cc`
Purpose: creates stack-profile mappings and interns frames/symbols against them. `CreateMapping` writes `stack_profile_mapping_table`; `InternFrame` routes through optional `JitCache`; `InternFrameImpl`/`CreateSymbol` populate frame and symbol tables.
Integration: common mapping abstraction shared by kernel/user/dummy mappings for symbolization and stack profiling. Risks/study notes: frame identity uses `(rel_pc, function_name)` within a mapping, so same PC with differing names produces multiple frames by design; symbol rows are emitted whenever source or line info exists.

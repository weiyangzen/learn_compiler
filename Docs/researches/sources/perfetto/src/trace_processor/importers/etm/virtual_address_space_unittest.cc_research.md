# Research: sources/perfetto/src/trace_processor/importers/etm/virtual_address_space_unittest.cc

Source group: `group-007505-69fa6f7d5dda`
Grouped report: `Docs/researches/groups/group-007505-69fa6f7d5dda_research.md`

## `sources/perfetto/src/trace_processor/importers/etm/virtual_address_space_unittest.cc`
Purpose: targeted tests for slab lookup semantics in empty, disjoint, and overlapping mapping layouts. Helpers synthesize `stack_profile_mapping_table` and `mmap_record_table` rows, then assert returned `MappingVersion::id()`.
Integration: validates the address/time resolution contract independent of ETM decode. Risks/study notes: tests cover core overlap precedence well, but do not exercise file-backed content copying or equal-timestamp/equal-address collision cases.

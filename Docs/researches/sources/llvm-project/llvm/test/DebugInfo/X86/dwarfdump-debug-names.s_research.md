# Research: sources/llvm-project/llvm/test/DebugInfo/X86/dwarfdump-debug-names.s

Source group: `group-006708-dc9fdb0b0d87`
Grouped report: `Docs/researches/groups/group-006708-dc9fdb0b0d87_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/X86/dwarfdump-debug-names.s`
Purpose: comprehensive `.debug_names` dumper test for multiple contributions, two DWARF32 indexes, and one DWARF64 index. It hand-builds bucket arrays, hashes, string offsets, abbreviation tables, and entry payloads referencing fake `.debug_info` offsets; checks printed headers, bucket contents, abbreviations, and entry forms such as `DW_IDX_die_offset`, `DW_IDX_type_unit`, and `DW_IDX_type_hash`. Dependencies are name-index parser across both width formats. Risk: highly layout-sensitive, but it exercises many fields that real producers rarely vary in one file.

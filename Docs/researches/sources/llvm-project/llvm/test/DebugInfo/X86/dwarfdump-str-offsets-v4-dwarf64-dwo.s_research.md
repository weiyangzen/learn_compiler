# Research: sources/llvm-project/llvm/test/DebugInfo/X86/dwarfdump-str-offsets-v4-dwarf64-dwo.s

Source group: `group-006708-dc9fdb0b0d87`
Grouped report: `Docs/researches/groups/group-006708-dc9fdb0b0d87_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/X86/dwarfdump-str-offsets-v4-dwarf64-dwo.s`
Purpose: checks pre-v5 DWARF64 split units using `DW_FORM_strx` against a `.debug_str_offsets.dwo` section that has no v5 header, only raw 64-bit entries. It includes one DWARF64 CU and one DWARF64 type unit plus `.debug_str.dwo` and `.debug_abbrev.dwo`. Dependencies are legacy DWO string-index semantics and DWARF64 unit parsing. Study note: this covers the GCC/GNU transitional format, not standard v5 tables.

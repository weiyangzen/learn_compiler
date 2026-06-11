# Research: sources/llvm-project/llvm/test/DebugInfo/X86/dwarfdump-rnglists-dwarf64.s

Source group: `group-006708-dc9fdb0b0d87`
Grouped report: `Docs/researches/groups/group-006708-dc9fdb0b0d87_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/X86/dwarfdump-rnglists-dwarf64.s`
Purpose: DWARF64 analogue of the v5 rnglists test, covering full CUs with `DW_AT_rnglists_base`, `DW_FORM_sec_offset` and `DW_FORM_rnglistx`, plus split-DWO rnglists and invalid offsets. Important sections are `.debug_rnglists` and `.debug_rnglists.dwo` with offset tables and `DW_RLE_start_end`, `start_length`, `base_address`, and `offset_pair` encodings. Dependencies are 64-bit unit headers, range-list table parsing, package/split behavior, and error reporting. Risk: many offset-width interactions make this a high-value regression test.

# Research: sources/llvm-project/llvm/test/DebugInfo/X86/dwarfdump-debug-loclists-dwarf64.s

Source group: `group-006708-dc9fdb0b0d87`
Grouped report: `Docs/researches/groups/group-006708-dc9fdb0b0d87_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/X86/dwarfdump-debug-loclists-dwarf64.s`
Purpose: positive DWARF64 loclists test. The `.debug_loclists` header uses the 64-bit marker, 64-bit total length, two offset table entries, and two `DW_LLE_offset_pair` lists with constant-stack-value expressions. Dependencies are DWARF64 loclists header parsing and offset-table addressing. Study note: this complements the 32-bit/error loclists tests with a clean 64-bit reference layout.

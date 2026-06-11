# Research: sources/llvm-project/llvm/test/DebugInfo/X86/debug-macro-macinfo.s

Source group: `group-006708-dc9fdb0b0d87`
Grouped report: `Docs/researches/groups/group-006708-dc9fdb0b0d87_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/X86/debug-macro-macinfo.s`
Purpose: verifies that one object may contain both `.debug_macro` and `.debug_macinfo`, and dwarfdump emits both correctly. The first section uses v5 `DW_MACRO_start_file`/`define_strp`; the second uses legacy `DW_MACINFO_start_file`/`define`. Dependencies are dual-section dispatch in `llvm-dwarfdump -debug-macro` and `.debug_str` lookup. Risk: easy place for one parser to shadow or suppress the other.

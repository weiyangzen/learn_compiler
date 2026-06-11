# Research: sources/llvm-project/llvm/test/DebugInfo/X86/debug-macro-strx-dwo.s

Source group: `group-006708-dc9fdb0b0d87`
Grouped report: `Docs/researches/groups/group-006708-dc9fdb0b0d87_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/X86/debug-macro-strx-dwo.s`
Purpose: positive DWO-path test for `.debug_macro.dwo` using `DW_MACRO_*_strx`. It adds `.debug_str_offsets.dwo`, `.debug_info.dwo`, and `.debug_abbrev.dwo` so the macro parser can discover the owning split CU and its macro contribution. Dependencies are split-CU header parsing, `DW_AT_macros`, and DWO string-offset lookup. Study note: this is the fuller split-DWARF analogue of the non-DWO `strx` tests.

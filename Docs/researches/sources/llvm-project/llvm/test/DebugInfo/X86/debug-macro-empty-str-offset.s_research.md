# Research: sources/llvm-project/llvm/test/DebugInfo/X86/debug-macro-empty-str-offset.s

Source group: `group-006708-dc9fdb0b0d87`
Grouped report: `Docs/researches/groups/group-006708-dc9fdb0b0d87_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/X86/debug-macro-empty-str-offset.s`
Purpose: negative test for `DW_FORM_strx` lookup in macro data when the CU points to a macro unit but lacks a valid string-offsets table. `.debug_info` includes `DW_AT_macros`, `.debug_macro` contains `DW_MACRO_define_strx`, and expected failure is `DW_FORM_strx used without a valid string offsets table`. Dependencies are CU attribute interpretation plus macro/string-offset integration. Risk: without this check, parsers may read garbage offsets.

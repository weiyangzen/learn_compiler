# Research: sources/llvm-project/llvm/test/DebugInfo/X86/debug-macro-multi-cu-strx.s

Source group: `group-006708-dc9fdb0b0d87`
Grouped report: `Docs/researches/groups/group-006708-dc9fdb0b0d87_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/X86/debug-macro-multi-cu-strx.s`
Purpose: tests multi-CU `.debug_macro` content where each CU has its own `DW_AT_str_offsets_base` and `DW_AT_macros`, and macro bodies use `DW_MACRO_*_strx`. Important data: two back-to-back CU headers, two macro unit contributions, two contributions in `.debug_str_offsets`, and shared `.debug_str`. Dependency is correct per-unit string table selection. Risk/study note: this catches a common bug class where the parser reuses the previous CU’s string-offset base.

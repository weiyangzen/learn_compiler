# Research: sources/llvm-project/llvm/test/DebugInfo/X86/debug-macro-empty-macro-offset.s

Source group: `group-006708-dc9fdb0b0d87`
Grouped report: `Docs/researches/groups/group-006708-dc9fdb0b0d87_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/X86/debug-macro-empty-macro-offset.s`
Purpose: negative test for `DW_MACRO_*_strx` when the owning CU has no discoverable macro contribution. Minimal `.debug_info`/`.debug_abbrev` define a v5 CU without `DW_AT_macros`, while `.debug_macro` starts with opcode `11`; expected error is `Macro contribution of the unit not found`. Dependency is the linkage from unit attributes to macro-section contributions. Study note: this checks contextual validation, not just local opcode decoding.

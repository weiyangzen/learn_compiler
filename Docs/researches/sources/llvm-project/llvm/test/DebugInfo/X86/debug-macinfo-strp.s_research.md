# Research: sources/llvm-project/llvm/test/DebugInfo/X86/debug-macinfo-strp.s

Source group: `group-006708-dc9fdb0b0d87`
Grouped report: `Docs/researches/groups/group-006708-dc9fdb0b0d87_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/X86/debug-macinfo-strp.s`
Purpose: validates that legacy `.debug_macinfo` rejects macro opcodes that belong to newer `*_strp` encoding families. The section contains only byte `5` (`DW_MACRO_define_strp`), and expected output is `DW_MACINFO_invalid`. Dependency is `llvm-dwarfdump -debug-macro`, which dumps both macro formats. Risk: small but important format-boundary test so new opcode tables do not bleed into old section semantics.

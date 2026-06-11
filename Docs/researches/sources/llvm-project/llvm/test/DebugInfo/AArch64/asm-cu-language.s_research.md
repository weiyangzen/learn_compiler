# Research: sources/llvm-project/llvm/test/DebugInfo/AArch64/asm-cu-language.s

Source group: `group-006706-8cd5d286ab16`
Grouped report: `Docs/researches/groups/group-006706-8cd5d286ab16_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/AArch64/asm-cu-language.s`
Checks DWARF compile-unit language encoding for pure assembly on AArch64 across DWARF versions 2, 4, and 6. The visible compatibility point is that older versions use `DW_AT_language = DW_LANG_Mips_Assembler`, while DWARF 6 uses `DW_AT_language_name = DW_LNAME_Assembly`.

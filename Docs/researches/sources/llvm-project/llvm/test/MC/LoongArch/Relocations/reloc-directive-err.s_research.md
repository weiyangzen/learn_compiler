# Research: sources/llvm-project/llvm/test/MC/LoongArch/Relocations/reloc-directive-err.s

Source group: `group-006916-57378d5102f6`
Grouped report: `Docs/researches/groups/group-006916-57378d5102f6_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/Relocations/reloc-directive-err.s`
Purpose: negative test for `.reloc` relocation-name parsing. It proves the textual assembler printer can echo unknown relocation names, but object emission must reject `R_INVALID`. Role: guards `.reloc` directive validation rather than instruction assembly. Study note: this split between pretty-print and object validation is deliberate.

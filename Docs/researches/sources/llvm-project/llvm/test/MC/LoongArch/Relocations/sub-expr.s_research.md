# Research: sources/llvm-project/llvm/test/MC/LoongArch/Relocations/sub-expr.s

Source group: `group-006916-57378d5102f6`
Grouped report: `Docs/researches/groups/group-006916-57378d5102f6_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/Relocations/sub-expr.s`
Purpose: checks how subtraction expressions lower to `*_PCREL` relocations in non-relax mode and to `ADD/SUB` pairs in relax mode when variability exists. Important symbols are sections `.sx`, `.sy`, labels `x`, `y`, and the relaxable `call36 foo` plus `la.pcrel`. Role: regression for the assembler’s symbolic-difference lowering rules across code/data sections. Study note: the mixed use of `.4byte`, `.8byte`, and constant-minus-label cases gives a compact map of supported forms.

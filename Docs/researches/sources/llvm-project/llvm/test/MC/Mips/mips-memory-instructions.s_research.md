# Research: sources/llvm-project/llvm/test/MC/Mips/mips-memory-instructions.s

Source group: `group-006924-8f8ef532d532`
Grouped report: `Docs/researches/groups/group-006924-8f8ef532d532_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips-memory-instructions.s`
- Purpose/coverage: compact positive syntax/encoding test for basic memory loads/stores on `mipsel` MIPS32r2, including omitted-zero-offset forms like `sw $7, ($5)` and `lw $7, ($7)`.
- Integration/risk/study notes: anchors parser acceptance and printer normalization for GPR/FPR memory ops (`sb/sc/sh/sw/swc1/swl`, `lb/lw/lbu/lh/lhu/ll`); because only simple in-range offsets are used, this file is a baseline companion to the macro-expansion stress tests.

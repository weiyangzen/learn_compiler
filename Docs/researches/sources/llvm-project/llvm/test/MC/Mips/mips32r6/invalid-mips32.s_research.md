# Research: sources/llvm-project/llvm/test/MC/Mips/mips32r6/invalid-mips32.s

Source group: `group-006926-089ece8e74c7`
Grouped report: `Docs/researches/groups/group-006926-089ece8e74c7_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips32r6/invalid-mips32.s`
Rejects MIPS32 instructions that are not valid in `mips32r6`, especially branch-likely FP forms, integer/floating conditional moves, and `madd/msub` integer variants. The important symbols are just the tested mnemonics; there is no code flow, only feature-error expectations. This integrates with the ISA-feature table and alias machinery; biggest risk is overlap with other negative files causing inconsistent coverage if one list changes and the others do not.

# Research: sources/llvm-project/llvm/test/MC/Mips/mips1/invalid-mips5.s

Source group: `group-006924-8f8ef532d532`
Grouped report: `Docs/researches/groups/group-006924-8f8ef532d532_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips1/invalid-mips5.s`
- Purpose/coverage: full MIPS5-on-MIPS1 negative suite, covering paired-single arithmetic/conversions, later FP indexed memory ops, conditional moves, and `ldc1/sdc1`.
- Integration/risk/study notes: integration role is broad matcher-feature regression coverage; because paired-single syntax is dense and overlaps ordinary FP naming, this file is a good study reference for what MIPS1 must reject.

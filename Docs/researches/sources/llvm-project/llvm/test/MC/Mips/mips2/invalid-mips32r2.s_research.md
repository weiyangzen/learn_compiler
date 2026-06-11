# Research: sources/llvm-project/llvm/test/MC/Mips/mips2/invalid-mips32r2.s

Source group: `group-006924-8f8ef532d532`
Grouped report: `Docs/researches/groups/group-006924-8f8ef532d532_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips2/invalid-mips32r2.s`
- Purpose/coverage: large MIPS32r2-on-MIPS2 reject suite covering `di/ei`, `ext/ins`, `rotr*`, `seb/seh/wsbh`, `pause`, FP indexed loads/stores, high-half FP moves, fused multiply-add/subtract variants, and many conditional-move forms.
- Integration/risk/study notes: important because it tests both ISA predicates and condition-code namespace restrictions together; this is one of the denser matcher-regression files in the subset.

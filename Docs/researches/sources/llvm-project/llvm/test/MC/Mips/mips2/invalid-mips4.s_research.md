# Research: sources/llvm-project/llvm/test/MC/Mips/mips2/invalid-mips4.s

Source group: `group-006924-8f8ef532d532`
Grouped report: `Docs/researches/groups/group-006924-8f8ef532d532_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips2/invalid-mips4.s`
- Purpose/coverage: full MIPS4-on-MIPS2 negative suite spanning 64-bit ops, FP long conversions, conditional moves, indexed FP memory, `eret`, and non-zero `fcc` condition codes.
- Integration/risk/study notes: functionally similar to the MIPS1 MIPS4 file but calibrated for MIPS2’s larger valid baseline; good study note is how many errors are still feature-gating rather than parser-shape failures.

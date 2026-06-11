# Research: sources/llvm-project/llvm/test/MC/Mips/mips2/invalid-mips4-wrong-error.s

Source group: `group-006924-8f8ef532d532`
Grouped report: `Docs/researches/groups/group-006924-8f8ef532d532_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips2/invalid-mips4-wrong-error.s`
- Purpose/coverage: targeted regression test for MIPS4-only instructions on MIPS2 that historically reported the wrong error class.
- Integration/risk/study notes: keeps non-zero `fcc` and `scd/sdl/sdr` failures honest; small but useful for preserving diagnostic specificity during matcher refactors.

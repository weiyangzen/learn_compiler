# Research: sources/llvm-project/llvm/test/MC/Mips/mips1/invalid-mips2-wrong-error.s

Source group: `group-006924-8f8ef532d532`
Grouped report: `Docs/researches/groups/group-006924-8f8ef532d532_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips1/invalid-mips2-wrong-error.s`
- Purpose/coverage: regression test on MIPS1 that several MIPS2-only memory instructions (`ldc2/ldc3/ll/sc/sdc2/sdc3`) are rejected with feature-gating diagnostics rather than misleading operand errors.
- Integration/risk/study notes: uses `not llvm-mc` and checks stderr only; its role is diagnostic quality control for ISA gating in the parser/matcher.

# Research: sources/llvm-project/llvm/test/MC/Mips/mips2/invalid-mips5-wrong-error.s

Source group: `group-006924-8f8ef532d532`
Grouped report: `Docs/researches/groups/group-006924-8f8ef532d532_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips2/invalid-mips5-wrong-error.s`
- Purpose/coverage: regression file documenting that paired-single MIPS5 mnemonics on MIPS2 currently fail as `unknown instruction`.
- Integration/risk/study notes: unlike the fuller invalid suites, this one exists to lock in present diagnostic behavior for unsupported `*.ps` mnemonics until the assembler learns to classify them more precisely.

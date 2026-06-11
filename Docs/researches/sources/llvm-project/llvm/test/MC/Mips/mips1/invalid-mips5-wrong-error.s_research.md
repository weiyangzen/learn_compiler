# Research: sources/llvm-project/llvm/test/MC/Mips/mips1/invalid-mips5-wrong-error.s

Source group: `group-006924-8f8ef532d532`
Grouped report: `Docs/researches/groups/group-006924-8f8ef532d532_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips1/invalid-mips5-wrong-error.s`
- Purpose/coverage: regression suite for paired-single (`*.ps`) instructions on MIPS1 that currently fail as `unknown instruction`, plus checks that non-zero `fcc` compare forms report the ISA-level `fcc` error.
- Integration/risk/study notes: it documents present diagnostic limitations rather than ideal behavior; useful as a map of unsupported paired-single mnemonic surface area.

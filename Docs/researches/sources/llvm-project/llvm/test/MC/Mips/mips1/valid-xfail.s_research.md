# Research: sources/llvm-project/llvm/test/MC/Mips/mips1/valid-xfail.s

Source group: `group-006924-8f8ef532d532`
Grouped report: `Docs/researches/groups/group-006924-8f8ef532d532_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips1/valid-xfail.s`
- Purpose/coverage: XFAIL harness for instructions that should be valid eventually (`lwc0`/`swc0` with named coprocessor-0 registers) but still fail; the test is inverted so any encoding causes XPASS.
- Integration/risk/study notes: this is intentional debt tracking rather than stable correctness coverage; it marks missing parser support without blocking the suite.

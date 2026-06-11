# Research: sources/llvm-project/llvm/test/MC/Mips/mips2/invalid-mips32r2-xfail.s

Source group: `group-006924-8f8ef532d532`
Grouped report: `Docs/researches/groups/group-006924-8f8ef532d532_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips2/invalid-mips32r2-xfail.s`
- Purpose/coverage: known-failing negative test that `rdhwr $sp,$11` should be rejected on MIPS2 but currently is not; XFAIL keeps the issue visible.
- Integration/risk/study notes: this is explicit technical-debt tracking for ISA gating of `rdhwr`; the inverted `not FileCheck` pattern means it XPASSes when the assembler finally starts rejecting it.

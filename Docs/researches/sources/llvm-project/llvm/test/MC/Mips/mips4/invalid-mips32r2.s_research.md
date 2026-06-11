# Research: sources/llvm-project/llvm/test/MC/Mips/mips4/invalid-mips32r2.s

Source group: `group-006926-089ece8e74c7`
Grouped report: `Docs/researches/groups/group-006926-089ece8e74c7_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips4/invalid-mips32r2.s`
Negative test for MIPS32r2 additions (`di`, `ei`, `ext`, `ins`) when assembling for `mips4`. It is a straightforward feature-gating file with no symbols or control flow. Integration value is in ensuring later bitfield and interrupt-control instructions do not leak into older ISA targets.

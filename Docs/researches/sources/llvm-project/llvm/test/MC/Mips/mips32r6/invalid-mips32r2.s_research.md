# Research: sources/llvm-project/llvm/test/MC/Mips/mips32r6/invalid-mips32r2.s

Source group: `group-006926-089ece8e74c7`
Grouped report: `Docs/researches/groups/group-006926-089ece8e74c7_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips32r6/invalid-mips32r2.s`
Short feature-gating test for instructions associated with later/other ISA variants as seen from `mips32r6`: `lwupc` plus older four-operand FP fused multiply-add/subtract families. It verifies these are rejected with the standard “CPU feature not currently enabled” error. Study note: the filename is version-oriented, but the content is really about the r6 acceptance boundary.

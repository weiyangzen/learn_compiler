# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/eon-diagnostics.s

Source group: `group-006729-e2b75bbcf662`
Grouped report: `Docs/researches/groups/group-006729-e2b75bbcf662_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/eon-diagnostics.s`
Negative test for immediate `eon`, checking logical-immediate validity, tied operand equality between destination and source, and predicated-MOVPRFX restrictions. It highlights that `eon` is represented through complemented-immediate logic, so canonicalization bugs are a realistic risk.

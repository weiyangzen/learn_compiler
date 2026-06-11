# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/cdot-diagnostics.s

Source group: `group-006736-7fc6dee2d270`
Grouped report: `Docs/researches/groups/group-006736-7fc6dee2d270_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/cdot-diagnostics.s`
Comprehensive negative test for complex dot-product forms, covering valid accumulator/input width pairs, restricted indexed-vector register ranges, lane-index bounds, rotation domain (`0/90/180/270`), and MOVPRFX hazards for both plain and indexed forms. This is one of the richer parser tests in the set because it combines width, lane, rotation, and register-class constraints.

# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/zip1-diagnostics.s

Source group: `group-006736-7fc6dee2d270`
Grouped report: `Docs/researches/groups/group-006736-7fc6dee2d270_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/zip1-diagnostics.s`
Negative test for overloaded `zip1` on vectors and predicates, checking kind/width mismatches, missing operands, invalid register numbers, mixed register classes, and MOVPRFX hazards. The risk profile is the same as `uzp*`: parser overload ambiguity and exact diagnostic wording.

# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/cadd-diagnostics.s

Source group: `group-006736-7fc6dee2d270`
Grouped report: `Docs/researches/groups/group-006736-7fc6dee2d270_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/cadd-diagnostics.s`
Negative diagnostics for complex add `cadd`, checking tied destination/source-1 and allowed rotations only (`90` or `270`). It also verifies predicated-MOVPRFX unpredictability, so it touches both immediate-domain validation and hazard logic.

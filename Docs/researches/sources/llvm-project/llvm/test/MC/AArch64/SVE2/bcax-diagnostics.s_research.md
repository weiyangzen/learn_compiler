# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/bcax-diagnostics.s

Source group: `group-006736-7fc6dee2d270`
Grouped report: `Docs/researches/groups/group-006736-7fc6dee2d270_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/bcax-diagnostics.s`
Negative test for `bcax`, covering width mismatches, tied destination/source-1 requirement, and predicated-MOVPRFX hazard diagnostics. Since visible aliases collapse all widths to `.d` semantics, parser width handling is a central risk area.

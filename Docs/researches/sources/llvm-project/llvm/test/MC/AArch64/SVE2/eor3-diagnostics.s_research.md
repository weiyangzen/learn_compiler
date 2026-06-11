# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/eor3-diagnostics.s

Source group: `group-006736-7fc6dee2d270`
Grouped report: `Docs/researches/groups/group-006736-7fc6dee2d270_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/eor3-diagnostics.s`
Negative diagnostics for three-input exclusive-or `eor3`, checking width consistency, tied destination/source-1, and predicated-MOVPRFX incompatibility. Because visible aliases collapse to `.d` behavior, width validation is especially important here.

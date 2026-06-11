# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/addhnt-diagnostics.s

Source group: `group-006736-7fc6dee2d270`
Grouped report: `Docs/researches/groups/group-006736-7fc6dee2d270_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/addhnt-diagnostics.s`
Negative parser test for `addhnt`, mirroring `addhnb` but for the top half. It mainly protects operand-width rules and movprfx hazard diagnostics.

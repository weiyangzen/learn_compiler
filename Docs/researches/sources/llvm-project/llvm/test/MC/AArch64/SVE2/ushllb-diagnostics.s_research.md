# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/ushllb-diagnostics.s

Source group: `group-006739-593e5c7acae2`
Grouped report: `Docs/researches/groups/group-006739-593e5c7acae2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/ushllb-diagnostics.s`
Purpose: diagnostics for unsigned shift-left-long bottom `ushllb`. It checks lane-width-dependent immediate ranges, rejects invalid same-width forms, and disallows both predicated and unpredicated `movprfx` before the instruction.

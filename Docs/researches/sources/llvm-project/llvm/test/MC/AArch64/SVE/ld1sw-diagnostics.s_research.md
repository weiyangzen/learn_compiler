# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1sw-diagnostics.s

Source group: `group-006732-226cf6b15eaa`
Grouped report: `Docs/researches/groups/group-006732-226cf6b15eaa_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1sw-diagnostics.s`
Negative tests for `ld1sw` operand validation. The file fixes the visible rules: `.s` is an invalid result width, `mul vl` immediates stay in `[-8, 7]`, scalar+scalar requires `lsl #2`, scalar+vector forms require `#2` when shifted, vector+immediate indices must be multiples of 4 in `[0, 124]`, and `movprfx` before the instruction is rejected.

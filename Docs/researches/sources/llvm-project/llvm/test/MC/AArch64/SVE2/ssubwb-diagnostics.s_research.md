# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/ssubwb-diagnostics.s

Source group: `group-006739-593e5c7acae2`
Grouped report: `Docs/researches/groups/group-006739-593e5c7acae2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/ssubwb-diagnostics.s`
Purpose: negative validation for signed subtract-wide-bottom `ssubwb`. The file locks down width constraints and the `movprfx` incompatibility diagnostic; risk is primarily exact error-string brittleness.

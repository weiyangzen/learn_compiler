# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/ssublbt-diagnostics.s

Source group: `group-006739-593e5c7acae2`
Grouped report: `Docs/researches/groups/group-006739-593e5c7acae2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/ssublbt-diagnostics.s`
Purpose: negative tests for indexed top-half widening subtract `ssublbt`. It validates element-width rejection and the rule that following either unpredicated or predicated `movprfx` is diagnosed as unpredictable, which is important for hazard-rule stability.

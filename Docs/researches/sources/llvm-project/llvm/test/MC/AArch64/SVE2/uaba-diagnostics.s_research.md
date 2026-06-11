# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/uaba-diagnostics.s

Source group: `group-006739-593e5c7acae2`
Grouped report: `Docs/researches/groups/group-006739-593e5c7acae2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/uaba-diagnostics.s`
Purpose: diagnostics for unsigned absolute-difference accumulate `uaba`. It checks width mismatches and a specific hazard rule: predicated `movprfx` must be rejected with the “suggest using unpredicated movprfx” wording.

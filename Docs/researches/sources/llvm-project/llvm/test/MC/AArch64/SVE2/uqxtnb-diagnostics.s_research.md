# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/uqxtnb-diagnostics.s

Source group: `group-006739-593e5c7acae2`
Grouped report: `Docs/researches/groups/group-006739-593e5c7acae2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/uqxtnb-diagnostics.s`
Purpose: diagnostics for narrowing unsigned saturating extract-bottom `uqxtnb`. It rejects unsupported same-width element pairings and disallows both predicated and unpredicated `movprfx` before the instruction.

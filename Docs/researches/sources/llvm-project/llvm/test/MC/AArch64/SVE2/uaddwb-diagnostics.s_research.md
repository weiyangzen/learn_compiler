# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/uaddwb-diagnostics.s

Source group: `group-006739-593e5c7acae2`
Grouped report: `Docs/researches/groups/group-006739-593e5c7acae2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/uaddwb-diagnostics.s`
Purpose: negative diagnostics for unsigned add-wide-bottom `uaddwb`. It enforces the destination being one width wider than the third operand and preserves the `movprfx` unpredictability message.

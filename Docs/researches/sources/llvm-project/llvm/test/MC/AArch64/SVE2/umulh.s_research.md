# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/umulh.s

Source group: `group-006739-593e5c7acae2`
Grouped report: `Docs/researches/groups/group-006739-593e5c7acae2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/umulh.s`
Purpose: positive regression for `umulh` over all element widths. Unlike many widening ops it is same-width, so the main study value is its simple opcode progression and standard `sve2 or sme` gating.

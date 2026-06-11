# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/suqadd.s

Source group: `group-006739-593e5c7acae2`
Grouped report: `Docs/researches/groups/group-006739-593e5c7acae2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/suqadd.s`
Purpose: positive regression for predicated `suqadd` across all element widths plus `movprfx`-compatible sequences. Integration role is to pin mnemonic rendering, encodings, feature gating, and the fact that both predicated and unpredicated `movprfx` lead to accepted follow-up cases here.

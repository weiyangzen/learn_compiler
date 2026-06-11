# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/uqincd.s

Source group: `group-006736-7fc6dee2d270`
Grouped report: `Docs/researches/groups/group-006736-7fc6dee2d270_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/uqincd.s`
Positive MC test for `uqincd` on scalar and `z0.d` vector forms, with aliases, all patterns, and MOVPRFX-safe examples. It verifies encoder/decoder symmetry plus feature gating for `+sve` and `+sme`; study the clear split between scalar and vector encodings within one mnemonic family.

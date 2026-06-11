# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/sabd.s

Source group: `group-006734-8efbb228ad4d`
Grouped report: `Docs/researches/groups/group-006734-8efbb228ad4d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/sabd.s`
Positive test for `sabd`; it covers `.b/.h/.s/.d` encodings, feature gating, unknown decode, and legal `movprfx` sequences where destination and tied source match. Study note: `z4.d, p7/m, z4.d, z31.d` shows the tied-destination convention used repeatedly in SVE arithmetic.

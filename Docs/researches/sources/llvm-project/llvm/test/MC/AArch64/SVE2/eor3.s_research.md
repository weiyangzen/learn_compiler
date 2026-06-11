# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/eor3.s

Source group: `group-006736-7fc6dee2d270`
Grouped report: `Docs/researches/groups/group-006736-7fc6dee2d270_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/eor3.s`
Positive test for `eor3` plus its `.b/.h/.s` aliases printing canonically as `.d`. It verifies alias normalization, encoding, feature gating, and safe unpredicated MOVPRFX sequencing; this is the bitwise sibling of `bcax.s`.

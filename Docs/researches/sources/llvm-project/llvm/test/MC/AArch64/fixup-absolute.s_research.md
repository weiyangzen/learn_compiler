# Research: sources/llvm-project/llvm/test/MC/AArch64/fixup-absolute.s

Source group: `group-006752-45bc15958535`
Grouped report: `Docs/researches/groups/group-006752-45bc15958535_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/fixup-absolute.s`
Purpose: validates unsigned absolute chunk extraction for `movz/movk` across one-, two-, three-, and four-part constants defined before/after use. Important symbols are `#:abs_g0/g1/g2/g3` and `_nc`; integration is absolute fixup evaluation, with study value in verifying forward references do not change encoding.

# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/usra.s

Source group: `group-006739-593e5c7acae2`
Grouped report: `Docs/researches/groups/group-006739-593e5c7acae2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/usra.s`
Purpose: positive test for `usra` across `.b/.h/.s/.d` with min/max immediates, plus a compatible unpredicated `movprfx` sequence. Study note: the encoding family is closely parallel to `ursra.s` but without rounding.

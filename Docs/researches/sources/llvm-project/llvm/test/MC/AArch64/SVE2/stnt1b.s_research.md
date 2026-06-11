# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/stnt1b.s

Source group: `group-006739-593e5c7acae2`
Grouped report: `Docs/researches/groups/group-006739-593e5c7acae2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/stnt1b.s`
Purpose: positive MC coverage for `stnt1b` using both shorthand and braced vector-list syntax, with and without explicit `x` offsets, for `.s` and `.d` address/data widths. Unlike many neighboring files it requires `sve2` only, and explicitly rejects `+sme`, so the feature-gate contract matters here.

# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/ld1w.s

Source group: `group-006718-d5869322afa6`
Grouped report: `Docs/researches/groups/group-006718-d5869322afa6_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/ld1w.s`
This is the `ld1w` positive suite, identical in structure to the other load files but using `lsl #2` addressing scale for `.s` elements. It validates grouped destination syntax, predication, base/index registers, and base-plus-VL immediates. In the larger test set it acts as the 32-bit midpoint between `ld1h` and `ld1d`, so it is useful for spotting scale-field patterns.

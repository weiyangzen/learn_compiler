# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/smulh.s

Source group: `group-006738-995b22cd1d5b`
Grouped report: `Docs/researches/groups/group-006738-995b22cd1d5b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/smulh.s`
Positive encoding test for `smulh` across `.b/.h/.s/.d` vector widths, with `CHECK-ERROR` ensuring SVE2/SME gating and `CHECK-UNKNOWN` ensuring no accidental non-SVE2 decode. Its integration role is to pin canonical encodings for the elementwise signed multiply-high family; study note is the absence of indexed forms here versus `sqdmulh`/`sqrdmulh`.

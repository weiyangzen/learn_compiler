# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqdmulh.s

Source group: `group-006738-995b22cd1d5b`
Grouped report: `Docs/researches/groups/group-006738-995b22cd1d5b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqdmulh.s`
Positive regression for `sqdmulh` on full-vector and indexed-lane forms across `.b/.h/.s/.d`, with standard feature-gating and unknown decode checks. This file ties together the parser and encoder for both elementwise and scalar-lane sourced variants; study note is the lane range progression `[7,3,1]` by width.

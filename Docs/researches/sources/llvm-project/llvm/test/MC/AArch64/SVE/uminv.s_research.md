# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/uminv.s

Source group: `group-006735-ff3f3e0459c3`
Grouped report: `Docs/researches/groups/group-006735-ff3f3e0459c3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/uminv.s`
Positive encode/decode matrix for `uminv` from `z31.{b,h,s,d}` into scalar `b0/h0/s0/d0`, with feature gating and unknown-decode checks. It is the reduction counterpart to `umin.s` and helps keep horizontal-min encodings distinct from horizontal-max.

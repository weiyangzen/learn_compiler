# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/fminnmqv-diagnostics.s

Source group: `group-006740-bc0d78a15891`
Grouped report: `Docs/researches/groups/group-006740-bc0d78a15891_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/fminnmqv-diagnostics.s`
Negative test for `fminnmqv`. It validates restricted predicates, `v`-only destination type, and matching FP widths.

Integration role: parser diagnostics for FP min-number reduction. Study note: same operand grammar as the other FP `qv` reductions.

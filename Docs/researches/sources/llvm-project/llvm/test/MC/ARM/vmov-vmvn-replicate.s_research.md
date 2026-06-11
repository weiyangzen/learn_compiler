# Research: sources/llvm-project/llvm/test/MC/ARM/vmov-vmvn-replicate.s

Source group: `group-006910-b747c5ce598d`
Grouped report: `Docs/researches/groups/group-006910-b747c5ce598d_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/vmov-vmvn-replicate.s`
Purpose: positive NEON immediate replication test, proving wide constants canonicalize to smaller lane-based forms like `vmov.i8`, `vmov.i16`, or `vmov.i32`, and likewise for `vmvn`. Important insight is that large repeated-pattern immediates are printed in their canonical smallest-form representation. Risk: both parser and pretty-printer behavior are locked down here.

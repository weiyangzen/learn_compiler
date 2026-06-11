# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/luti4-diagnostics.s

Source group: `group-006718-d5869322afa6`
Grouped report: `Docs/researches/groups/group-006718-d5869322afa6_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/luti4-diagnostics.s`
This file is the `luti4` negative counterpart, mirroring `luti2-diagnostics.s` but with narrower lane ranges because each lookup consumes more source data per step. It verifies malformed list sizes, misaligned list starts, and invalid `.d` suffixes in addition to lane bounds. The important study point is that `luti2` and `luti4` share most grammar but differ materially in allowed lane ranges.

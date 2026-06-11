# Research: sources/llvm-project/llvm/test/MC/AArch64/CSSC/ctz_32.s

Source group: `group-006711-69bc08f613b3`
Grouped report: `Docs/researches/groups/group-006711-69bc08f613b3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/CSSC/ctz_32.s`
Purpose: positive CSSC test for 32-bit `ctz`. Important cases cover a few registers plus `wzr`, with encoding and feature gating checks. Dependencies/integration: standard CSSC MC/disassembly harness. Risks/study notes: complements `cnt` and `abs` in the scalar bit-manipulation subset.

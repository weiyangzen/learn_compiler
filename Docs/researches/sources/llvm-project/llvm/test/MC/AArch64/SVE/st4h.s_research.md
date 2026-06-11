# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/st4h.s

Source group: `group-006735-ff3f3e0459c3`
Grouped report: `Docs/researches/groups/group-006735-ff3f3e0459c3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/st4h.s`
Positive encode/disassemble regression for `st4h`, including a wraparound contiguous list `{ z29.h, z30.h, z31.h, z0.h }`. That wraparound case is the notable study point because it exercises modulo-32 sequential-list encoding for four-register groups, a common source of off-by-one decoder bugs.

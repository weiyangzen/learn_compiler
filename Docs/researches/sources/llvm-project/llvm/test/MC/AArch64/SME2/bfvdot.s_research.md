# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/bfvdot.s

Source group: `group-006716-f59079acc70d`
Grouped report: `Docs/researches/groups/group-006716-f59079acc70d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/bfvdot.s`
Positive tests for `bfvdot` under `+sme2`. It covers `za.s[wX, imm, vgx2]`, 2-vector BF16 lists, and indexed BF16 lanes, including alias printing without explicit `vgx2` in some source spellings. Dependencies are the standard MC/disassembler round-trip plus feature gating. Study note: this file is the clearest positive reference for the instruction’s reduced lane space and fixed `vgx2` grouping.

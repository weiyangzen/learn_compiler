# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/fcvtlt_z.s

Source group: `group-006742-2ae1bc7094f3`
Grouped report: `Docs/researches/groups/group-006742-2ae1bc7094f3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/fcvtlt_z.s`
Positive encoding regression for `fcvtlt` with representative `s<-h` and `d<-s` forms. Dependencies and integration follow the standard SVE2p2 MC harness; study note: compare it with `fcvtnt_z.s` to see lower-vs-top-half opcode placement.

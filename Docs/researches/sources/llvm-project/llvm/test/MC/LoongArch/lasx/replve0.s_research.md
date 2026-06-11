# Research: sources/llvm-project/llvm/test/MC/LoongArch/lasx/replve0.s

Source group: `group-006916-57378d5102f6`
Grouped report: `Docs/researches/groups/group-006916-57378d5102f6_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/lasx/replve0.s`
Purpose: covers replication of element 0 via `xvreplve0.{b,h,w,d,q}`. Role: regression for a compact unary/broadcast family including the `q` form. Study note: this file shows the mnemonic special-cases fixed index 0 into the opcode rather than an explicit immediate.

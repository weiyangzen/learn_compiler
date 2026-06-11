# Research: sources/llvm-project/llvm/test/MC/LoongArch/lasx/replve.s

Source group: `group-006916-57378d5102f6`
Grouped report: `Docs/researches/groups/group-006916-57378d5102f6_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/lasx/replve.s`
Purpose: verifies vector-element replication using a GPR-supplied index via `xvreplve.{b,h,w,d}`. Role: protects mixed vector/GPR operand parsing and width-specific opcode selection. Study note: immediate-index replication is covered by `repl128vei.s` and `replve0.s`.

# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/whilelt.s

Source group: `group-006742-2ae1bc7094f3`
Grouped report: `Docs/researches/groups/group-006742-2ae1bc7094f3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/whilelt.s`
Positive opcode/pretty-printer regression for `whilelt`. Key configuration is the dual acceptance of `+sme2` and `+sve2p1`, plus `CHECK-UNKNOWN` under disabled features; visible operands cover PN and paired-list forms across all element sizes and `vlx2`/`vlx4`, giving broad but still sampled MC coverage.

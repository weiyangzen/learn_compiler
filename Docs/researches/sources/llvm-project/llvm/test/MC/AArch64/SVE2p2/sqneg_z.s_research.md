# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/sqneg_z.s

Source group: `group-006742-2ae1bc7094f3`
Grouped report: `Docs/researches/groups/group-006742-2ae1bc7094f3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/sqneg_z.s`
Positive MC regression for `sqneg` over all integer widths. Study it with `sqabs_z.s`: the operand shape is identical and only the opcode subfield changes, which is exactly what this file guards.

# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/lastp.s

Source group: `group-006742-2ae1bc7094f3`
Grouped report: `Docs/researches/groups/group-006742-2ae1bc7094f3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/lastp.s`
Positive encoding regression for `lastp xD, pN, pM.{b|h|s|d}`. It mirrors `firstp.s`, protecting the alternate opcode while reusing the same scalar-destination and predicate-operand shape.

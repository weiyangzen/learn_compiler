# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/directive-arch-negative.s

Source group: `group-006742-2ae1bc7094f3`
Grouped report: `Docs/researches/groups/group-006742-2ae1bc7094f3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/directive-arch-negative.s`
Assembler-directive negative test: `.arch armv9-a+sve2p2` is immediately canceled by `.arch armv9-a+nosve2p2`, and `bfcvtnt` must fail. Its integration role is feature-state tracking inside the assembler rather than instruction encoding itself.

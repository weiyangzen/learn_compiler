# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/expand.s

Source group: `group-006742-2ae1bc7094f3`
Grouped report: `Docs/researches/groups/group-006742-2ae1bc7094f3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/expand.s`
Positive encoding file for `expand` across `.b/.h/.s/.d`. The RUN matrix is the standard SVE2p2 asm/disasm/unknown/roundtrip harness; integration-wise it locks opcode selection for expansion from compacted elements, with risk limited to one sample per width.

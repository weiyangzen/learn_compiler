# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/frint32x.s

Source group: `group-006742-2ae1bc7094f3`
Grouped report: `Docs/researches/groups/group-006742-2ae1bc7094f3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/frint32x.s`
Positive encoding test for merge-predicated `frint32x`, including legal preceding `movprfx` examples in both predicated and unpredicated forms. That makes its integration role slightly richer: it covers not just opcode bits but also accepted instruction sequencing with `/m`.

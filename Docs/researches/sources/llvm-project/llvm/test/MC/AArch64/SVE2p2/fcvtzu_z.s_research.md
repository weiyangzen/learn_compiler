# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/fcvtzu_z.s

Source group: `group-006742-2ae1bc7094f3`
Grouped report: `Docs/researches/groups/group-006742-2ae1bc7094f3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/fcvtzu_z.s`
Positive MC regression for `fcvtzu` covering half/single/double source variants and integer destination widths. Integration role is to keep unsigned conversion encodings and textual spellings distinct from the signed `fcvtzs` family despite similar operand shapes.

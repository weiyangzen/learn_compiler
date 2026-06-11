# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/sabdlb.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sabdlb.s`
Purpose: positive coverage for `sabdlb` across legal widening width pairs. Standard SVE2/SME gating and unknown fallback are used. Integration role is opcode regression coverage for bottom-half signed abs-diff long. Study note: `z31.d, z31.s, z31.s` is the widest legal form shown.

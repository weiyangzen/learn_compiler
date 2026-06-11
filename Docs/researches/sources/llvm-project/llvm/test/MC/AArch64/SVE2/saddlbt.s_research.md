# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/saddlbt.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/saddlbt.s`
Purpose: positive coverage for `saddlbt` across the three legal width ladders. Standard SVE2/SME gating and unknown fallback apply. Integration role is backend regression coverage for this mixed-half add-long opcode. Study note: compare against `saddlb.s` and `saddlt.s` to understand LLVM’s naming-to-opcode mapping.

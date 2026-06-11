# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/sabalt.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sabalt.s`
Purpose: positive encoding coverage for `sabalt` on all three legal width ladders, plus a legal plain `movprfx` prefix. Integration role is backend regression protection for top-half signed abs-diff accumulate long. Study note: compare with `sabalb.s` to see only the sub-opcode difference.

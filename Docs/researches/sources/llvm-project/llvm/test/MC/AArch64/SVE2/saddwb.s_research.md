# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/saddwb.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/saddwb.s`
Purpose: positive coverage for `saddwb` on `.h/.s/.d` destinations with narrower second operands. Integration role is backend regression protection for signed add-wide bottom. Study note: the operand pattern `zD.wide, zN.wide, zM.narrow` is the key semantic rule encoded by the examples.

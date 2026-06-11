# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/saba.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/saba.s`
Purpose: positive coverage for `saba` over `.b/.h/.s/.d`, plus a legal plain `movprfx` case. Integration role is standard opcode and feature-gating regression coverage for signed absolute-difference accumulate. Study note: the family is shared by SVE2 and SME, as shown by the `RUN` matrix.

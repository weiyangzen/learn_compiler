# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/sbclt.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sbclt.s`
Purpose: positive encode/decode coverage for `sbclt` on `.s` and `.d`, with a legal plain `movprfx` case. Integration role is opcode regression protection for the top-half subtract-with-carry form. Study note: compare bytes with `sbclb.s` for the expected sub-opcode shift.

# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/sbclb.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sbclb.s`
Purpose: positive coverage for `sbclb` on `.s` and `.d`, plus legal plain `movprfx` prefixing. Integration role is opcode regression coverage for subtract-with-carry lower-half behavior. Study note: the file is deliberately narrow because the family only exists for wider element sizes.

# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/smaxp.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/smaxp.s`
Purpose: positive encode/decode coverage for `smaxp` across `.b/.h/.s/.d`, plus legal predicated and plain `movprfx` combinations. Integration role is opcode and prefix-compatibility regression protection for signed pairwise max. Study note: the prefixed examples are chosen to exercise both the lowest and highest restricted predicate cases.

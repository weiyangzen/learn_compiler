# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/rshrnt.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/rshrnt.s`
Purpose: positive coverage for `rshrnt` on all legal width ladders with boundary immediates. Integration role is encoding/disassembly regression coverage for the top-half rounding shift-right narrow form. Study note: comparing byte encodings with `rshrnb.s` is useful for locating the opcode-bit distinction.

# Research: sources/llvm-project/llvm/test/MC/LoongArch/Basic/Integer/bit-shift.s

Source group: `group-006915-5e8ca2aa694d`
Grouped report: `Docs/researches/groups/group-006915-5e8ca2aa694d_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/Basic/Integer/bit-shift.s`
Encoding suite for register and immediate shifts/rotates on word and, conditionally, doubleword sizes. Important symbols are `sll/srl/sra/rotr`, plus immediate forms `slli/srli/srai/rotri`; it integrates as core bit-shift opcode coverage. Risk is straightforward, with the main distinction being immediate width differences between LA32 and LA64.

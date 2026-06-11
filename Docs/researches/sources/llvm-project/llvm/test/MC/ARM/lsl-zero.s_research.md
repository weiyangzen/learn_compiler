# Research: sources/llvm-project/llvm/test/MC/ARM/lsl-zero.s

Source group: `group-006906-f959a5f3b217`
Grouped report: `Docs/researches/groups/group-006906-f959a5f3b217_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/lsl-zero.s`
Purpose: positive coverage that `lsl #0` and `mov ..., lsl #0` encode as `mov`, including correct 32-bit encodings inside IT blocks. Important symbols are `lsl sp,r0,#0`, `lsl r0,sp,#0`, and conditional `lsleq/lslseq/moveq/movseq`. Integration role is alias selection plus IT-block-sensitive width choice in Thumb.

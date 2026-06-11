# Research: sources/llvm-project/llvm/test/MC/Xtensa/Core/memory.s

Source group: `group-006985-ffa39c52a93d`
Grouped report: `Docs/researches/groups/group-006985-ffa39c52a93d_research.md`

## `sources/llvm-project/llvm/test/MC/Xtensa/Core/memory.s`
This test covers basic Xtensa load/store encodings: `l8ui`, `l16si`, `l16ui`, `l32i`, `s8i`, `s16i`, and `s32i`, again with `sp` aliasing `a1`. Integration role is baseline memory-format encoding coverage for `RRI8` forms and offset scaling. Risk is mostly around scaled-offset interpretation, since some load/store classes encode byte/halfword/word offsets differently.

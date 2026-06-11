# Research: sources/llvm-project/llvm/test/MC/Xtensa/windowed.s

Source group: `group-006985-ffa39c52a93d`
Grouped report: `Docs/researches/groups/group-006985-ffa39c52a93d_research.md`

## `sources/llvm-project/llvm/test/MC/Xtensa/windowed.s`
This `+windowed` suite covers the windowed-register ABI instructions: `entry`, `movsp`, `call4/8/12`, `callx4/8/12`, `retw`, `_retw`, `rotw`, `l32e`, `s32e`, `rfwo`, `rfwu`, and CSRs `windowbase/windowstart`. Integration role is major feature coverage for Xtensa’s register-window calling convention. Study note: this is one of the most ABI-relevant Xtensa tests because it touches prologue/epilogue primitives and call encodings.

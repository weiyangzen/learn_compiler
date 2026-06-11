# Research: sources/llvm-project/llvm/test/MC/ARM/thumb2-b.w-encodingT4.s

Source group: `group-006910-b747c5ce598d`
Grouped report: `Docs/researches/groups/group-006910-b747c5ce598d_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/thumb2-b.w-encodingT4.s`
Purpose: regression test for Thumb2 `b.w` T4 encoding on a large positive offset. Important setup is `.thumb_func _foo` plus `.space 0x37c6` to put `_foo` at the right origin before assembling `b.w 0x3680c`. Integration role is exact immediate-bit placement in the encoder.

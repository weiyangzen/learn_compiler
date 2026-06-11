# Research: sources/llvm-project/llvm/test/MC/ARM/neont2-abs-encoding.s

Source group: `group-006909-b78c77b60b9a`
Grouped report: `Docs/researches/groups/group-006909-b78c77b60b9a_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/neont2-abs-encoding.s`
Thumb-2 NEON unary-op test for `vabs.*` and saturating `vqabs.*` across `d` and `q` registers, with `.code 16` and `thumb-unknown-unknown`. Key configuration is the Thumb target plus element-type suffixes (`s8/s16/s32/f32`) that drive distinct opcodes. This integrates with the Thumb NEON encoder path; study focus is how lane width and `d`/`q` register width map into the high opcode bits.

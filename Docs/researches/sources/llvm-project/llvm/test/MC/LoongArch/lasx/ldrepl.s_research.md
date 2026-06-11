# Research: sources/llvm-project/llvm/test/MC/LoongArch/lasx/ldrepl.s

Source group: `group-006916-57378d5102f6`
Grouped report: `Docs/researches/groups/group-006916-57378d5102f6_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/lasx/ldrepl.s`
Purpose: tests replicated-load instructions `xvldrepl.{b,h,w,d}` with width-scaled offsets. Role: protects memory-format parsing and encoding for replicate-load opcodes. Study note: invalid scaled offset ranges are covered in `invalid-imm.s`.

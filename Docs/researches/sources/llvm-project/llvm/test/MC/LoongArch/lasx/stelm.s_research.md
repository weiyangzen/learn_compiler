# Research: sources/llvm-project/llvm/test/MC/LoongArch/lasx/stelm.s

Source group: `group-006916-57378d5102f6`
Grouped report: `Docs/researches/groups/group-006916-57378d5102f6_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/lasx/stelm.s`
Purpose: verifies element-store instructions `xvstelm.{b,h,w,d}` with scaled offsets and element indices. Role: protects a memory family with both offset-scaling and lane-index immediate constraints. Study note: its invalid offset/index cases are extensively covered in `invalid-imm.s`.

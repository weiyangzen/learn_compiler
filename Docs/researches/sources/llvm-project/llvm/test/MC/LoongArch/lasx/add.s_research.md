# Research: sources/llvm-project/llvm/test/MC/LoongArch/lasx/add.s

Source group: `group-006916-57378d5102f6`
Grouped report: `Docs/researches/groups/group-006916-57378d5102f6_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/lasx/add.s`
Purpose: positive encode/decode coverage for LASX `xvadd.{b,h,w,d,q}`. Important symbols are the sampled lane widths and fixed instruction bytes. Role: protects arithmetic opcode selection for 256-bit vector add variants. Study note: `q` form is included, so this file spans both element-wise and widest-lane variant coverage.

# Research: sources/llvm-project/llvm/test/MC/LoongArch/lasx/extrins.s

Source group: `group-006916-57378d5102f6`
Grouped report: `Docs/researches/groups/group-006916-57378d5102f6_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/lasx/extrins.s`
Purpose: verifies `xvextrins.{b,h,w,d}` with encoded 8-bit control immediates. Role: guards a packed-field insertion/extraction family with byte-sized control words. Study note: the large literal values show these are not simple lane indices but encoded control operands.

# Research: sources/llvm-project/llvm/test/MC/LoongArch/lasx/shuf.s

Source group: `group-006916-57378d5102f6`
Grouped report: `Docs/researches/groups/group-006916-57378d5102f6_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/lasx/shuf.s`
Purpose: positive coverage for shuffle instructions `xvshuf.b` and `xvshuf.{h,w,d}`. Important detail: `xvshuf.b` is four-operand while the wider forms are three-operand in this surface syntax. Role: protects one of the more structurally varied permutation families. Study note: immediate shuffles are separated into `shuf4i.s`.

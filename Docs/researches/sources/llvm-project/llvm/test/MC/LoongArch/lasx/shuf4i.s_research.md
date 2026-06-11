# Research: sources/llvm-project/llvm/test/MC/LoongArch/lasx/shuf4i.s

Source group: `group-006916-57378d5102f6`
Grouped report: `Docs/researches/groups/group-006916-57378d5102f6_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/lasx/shuf4i.s`
Purpose: checks `xvshuf4i.{b,h,w,d}` with 8-bit control immediates. Role: protects immediate-control shuffle encoding and printer spelling. Study note: together with `permi.s` and `extrins.s`, this file represents the packed-control-immediate part of the LASX permute surface.

# Research: sources/llvm-project/llvm/test/MC/LoongArch/lasx/pickve.s

Source group: `group-006916-57378d5102f6`
Grouped report: `Docs/researches/groups/group-006916-57378d5102f6_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/lasx/pickve.s`
Purpose: checks element-pick-from-vector instructions `xvpickve.{w,d}` with immediate lane selectors. Role: protects lane-index immediate parsing and encoding. Study note: extraction to GPR is handled separately in `pickve2gr.s`.

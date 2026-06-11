# Research: sources/llvm-project/llvm/test/MC/LoongArch/lasx/setallnez.s

Source group: `group-006916-57378d5102f6`
Grouped report: `Docs/researches/groups/group-006916-57378d5102f6_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/lasx/setallnez.s`
Purpose: checks `xvsetallnez.{b,h,w,d}` to set an FCC bit if all elements are nonzero. Role: protects FCC-producing aggregate predicate opcodes across lane widths. Study note: this is distinct from simple per-vector zero/nonzero tests in `set.s`.

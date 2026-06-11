# Research: sources/llvm-project/llvm/test/MC/LoongArch/lasx/permi.s

Source group: `group-006916-57378d5102f6`
Grouped report: `Docs/researches/groups/group-006916-57378d5102f6_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/lasx/permi.s`
Purpose: checks immediate permutation instructions `xvpermi.{w,d,q}` with 8-bit controls. Role: protects immediate-control permutation encoding across multiple lane groupings. Study note: the literal values emphasize these are packed control bytes, not simple indices.

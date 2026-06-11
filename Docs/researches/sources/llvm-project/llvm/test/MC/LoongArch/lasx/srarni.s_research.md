# Research: sources/llvm-project/llvm/test/MC/LoongArch/lasx/srarni.s

Source group: `group-006916-57378d5102f6`
Grouped report: `Docs/researches/groups/group-006916-57378d5102f6_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/lasx/srarni.s`
Purpose: verifies immediate narrowing rounded arithmetic-right-shift instructions `xvsrarni.*` across progressively wider source/result types. Role: guards packed immediate encoding for this family. Study note: the sampled `d.q` immediate shows the highest-width range class in use.

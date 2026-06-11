# Research: sources/llvm-project/llvm/test/MC/ARM/inst-thumb-suffixes.s

Source group: `group-006906-f959a5f3b217`
Grouped report: `Docs/researches/groups/group-006906-f959a5f3b217_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/inst-thumb-suffixes.s`
Purpose: negative test that ambiguous `.inst` in Thumb mode without width suffix is rejected. Important symbol is `.inst 0xff00`, which could plausibly be narrow or part of a wide encoding. Integration role is preventing silent mis-sizing of Thumb raw instructions.

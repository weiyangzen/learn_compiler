# Research: sources/llvm-project/llvm/test/MC/ARM/inst-arm-suffixes.s

Source group: `group-006906-f959a5f3b217`
Grouped report: `Docs/researches/groups/group-006906-f959a5f3b217_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/inst-arm-suffixes.s`
Purpose: negative test that `.inst.n` and `.inst.w` width suffixes are illegal in ARM mode. Important configuration is `.syntax unified`, `.arm`, and invalid directives inside function `suffixes_invalid_in_arm`. Integration role is directive validation by current ISA state; low complexity, but prevents ambiguous raw-instruction emission.

# Research: sources/llvm-project/llvm/test/MC/ARM/invalid-idiv.s

Source group: `group-006906-f959a5f3b217`
Grouped report: `Docs/researches/groups/group-006906-f959a5f3b217_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/invalid-idiv.s`
Purpose: negative coverage for divide instructions when the relevant ARM or Thumb divide feature is absent. Important configuration spans Cortex-A15 with feature suppression and generic armv7/thumbv7; symbols are `sdiv` and `udiv`. Integration role is subtarget feature gating and candidate-note emission; study note: separate “divide in ARM” and “divide in THUMB” requirements are intentionally exposed.

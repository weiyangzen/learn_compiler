# Research: sources/llvm-project/llvm/test/MC/ARM/lsl-zero-errors.s

Source group: `group-006906-f959a5f3b217`
Grouped report: `Docs/researches/groups/group-006906-f959a5f3b217_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/lsl-zero-errors.s`
Purpose: negative tests around the rule that `lsl #0` aliases `mov`, so register legality should match `mov`. Important symbols use `pc` and `sp` across `lsl`, `lsls`, `mov ..., lsl #0`, and `movs ..., lsl #0`; configuration compares Thumbv7, Thumbv8, and ARMv7. Integration role is alias-aware validation and diagnostic quality; study note: the file documents several known inconsistencies via `FIXME`.

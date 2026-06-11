# Research: sources/llvm-project/llvm/test/MC/ARM/implicit-it.s

Source group: `group-006906-f959a5f3b217`
Grouped report: `Docs/researches/groups/group-006906-f959a5f3b217_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/implicit-it.s`
Purpose: tests explicit vs implicit IT policy modes (`never`, `always`, `arm`, `thumb`) and the different Thumb error/ARM warning behavior. Important sections `test1`..`test5` cover lone predicated ops, correct/incorrect explicit IT blocks, and condition inversion rules. Integration role is policy enforcement at parse/diagnostic time; study note: this file documents the cross-mode semantic split clearly.

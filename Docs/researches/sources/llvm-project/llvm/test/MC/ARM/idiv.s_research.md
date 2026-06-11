# Research: sources/llvm-project/llvm/test/MC/ARM/idiv.s

Source group: `group-006906-f959a5f3b217`
Grouped report: `Docs/researches/groups/group-006906-f959a5f3b217_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/idiv.s`
Purpose: positive coverage for canonical three-operand `sdiv`/`udiv` encodings across CPUs and feature flags. Important configuration mirrors `idiv-2op.s`; symbols are `sdiv r1, r2, r3` and `udiv r3, r4, r5`. Integration role is baseline hardware-divide acceptance and encoding; this file complements the alias-focused two-operand version.

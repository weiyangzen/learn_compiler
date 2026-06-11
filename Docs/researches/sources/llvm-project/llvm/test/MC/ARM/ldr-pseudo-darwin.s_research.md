# Research: sources/llvm-project/llvm/test/MC/ARM/ldr-pseudo-darwin.s

Source group: `group-006906-f959a5f3b217`
Grouped report: `Docs/researches/groups/group-006906-f959a5f3b217_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/ldr-pseudo-darwin.s`
Purpose: large Darwin-focused coverage for `ldr =expr/symbol` lowering to constant pools or immediate moves, plus section-merging and macro cases. Important symbols are functions `f3`..`f17`, many `Ltmp*` pools, symbol references `foo/bar/baz/f5/f12`, `.equ expr`, and multiple target variants (`armv5`, `armv7`, `thumbv5`, `thumbv7`, `thumbv8m.base`). Integration role is one of the core pseudo-instruction tests for Mach-O; risk is broad surface area spanning immediate materialization heuristics, section-local pool management, and target feature differences.

# Research: sources/llvm-project/llvm/test/MC/ARM/ldr-pseudo.s

Source group: `group-006906-f959a5f3b217`
Grouped report: `Docs/researches/groups/group-006906-f959a5f3b217_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/ldr-pseudo.s`
Purpose: ELF twin of the large Darwin `ldr` pseudo test, covering constant pools, symbol loads, macro use, expressions, and move/materialization heuristics across ARM/Thumb targets. Important symbols mirror the Darwin file (`f3`..`f17`, `foo/bar/baz`, `.equ expr`, `.Ltmp*`). Integration role is core pseudo-instruction lowering for ELF; risk is high because many MC layers interact: parser, constant-pool manager, target immediate encoders, and section emission.

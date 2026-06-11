# Research: sources/llvm-project/llvm/test/MC/ARM/load-store-acquire-release-v8.s

Source group: `group-006906-f959a5f3b217`
Grouped report: `Docs/researches/groups/group-006906-f959a5f3b217_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/load-store-acquire-release-v8.s`
Purpose: ARM-state counterpart for acquire/release instruction coverage, including sequential-register validation for doubleword forms. Important symbols are `ldaexd r2, r4, [r8]` and `stlexd r6, r2, r4, [r8]` negative cases, plus GNU alias shorthands. Integration role is ARM encoding and operand validation for v8 atomics; risk is pair-register sequencing logic.

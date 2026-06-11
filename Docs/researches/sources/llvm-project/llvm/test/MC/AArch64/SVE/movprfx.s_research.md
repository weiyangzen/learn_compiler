# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/movprfx.s

Source group: `group-006733-8abb3f50d286`
Grouped report: `Docs/researches/groups/group-006733-8abb3f50d286_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/movprfx.s`
Purpose: positive regression for standalone `movprfx`, especially the architectural exception allowing it to prefix `hlt`/`brk`, plus confirmation that a successful prefix does not leak to later instructions. Integration role: complements the diagnostic file by validating permitted consumption and state reset. Study note: the header comment lists destructive instructions whose dedicated files embed additional movprfx tests.

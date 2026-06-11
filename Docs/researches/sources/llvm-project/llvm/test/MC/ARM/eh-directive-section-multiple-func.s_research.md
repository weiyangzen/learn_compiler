# Research: sources/llvm-project/llvm/test/MC/ARM/eh-directive-section-multiple-func.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/eh-directive-section-multiple-func.s`
Purpose: checks the assembler restores the original section after emitting EH tables so multiple functions remain in the intended custom section. Important symbols are `func1` and `func2` in `.TEST1`; integration is section-stack management during extab/exidx emission; risk is object-layout sensitivity.

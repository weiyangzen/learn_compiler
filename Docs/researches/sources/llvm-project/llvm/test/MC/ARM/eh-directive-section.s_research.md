# Research: sources/llvm-project/llvm/test/MC/ARM/eh-directive-section.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/eh-directive-section.s`
Purpose: validates naming/linking rules for EH sections derived from custom code sections, with and without a leading dot. Important symbols are `func1` in `.TEST1` and `func2` in `TEST2`, yielding `.ARM.extab.TEST1`/`.ARM.exidx.TEST1` versus `.ARM.extabTEST2`/`.ARM.exidxTEST2`; integration is section-name transformation logic; risk is exact naming policy dependency.

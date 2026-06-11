# Research: sources/llvm-project/llvm/test/MC/ARM/eh-directive-personalityindex-diagnostics.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/eh-directive-personalityindex-diagnostics.s`
Purpose: validates `.personalityindex` rules: requires `.fnstart`, conflicts with `.cantunwind`, must precede `.handlerdata`, disallows multiple personality directives, and requires constant indices in range `[0,3]`. Important symbols are `function`, `ununwindable`, `nodata`, `multiple_personality*`, `invalid_expression`, `nonconstant_expression`, and `bad_index`; integration is indexed-personality EHABI frontend validation; risk is diagnostic brittleness.

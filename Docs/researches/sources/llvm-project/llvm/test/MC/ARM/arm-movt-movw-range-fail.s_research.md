# Research: sources/llvm-project/llvm/test/MC/ARM/arm-movt-movw-range-fail.s

Source group: `group-006903-a84790245c15`
Grouped report: `Docs/researches/groups/group-006903-a84790245c15_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/arm-movt-movw-range-fail.s`
Purpose: negative test for relocation range enforcement on `movw/movt`. Important symbols/config: global symbol `v`, `armv7-eabi`, `not llvm-mc`, and FileCheck caret diagnostics; dependencies/integration: ARM expression parser plus relocation-range validator; risk/study note: diagnostics are matched textually, so wording or caret placement changes will break the test.

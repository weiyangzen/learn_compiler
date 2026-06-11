# Research: sources/llvm-project/llvm/test/MC/ARM/eh-directive-text-section.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/eh-directive-text-section.s`
Purpose: baseline check that `.fnstart/.fnend` in `.text` create `.ARM.exidx` rather than `.ARM.exidx.text`, with correct `Link` to `.text`. Important symbol is `func1`; integration is default EH section naming and compact-model inline unwind encoding; risk is narrow but foundational.

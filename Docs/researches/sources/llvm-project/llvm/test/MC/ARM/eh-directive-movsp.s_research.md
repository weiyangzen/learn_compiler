# Research: sources/llvm-project/llvm/test/MC/ARM/eh-directive-movsp.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/eh-directive-movsp.s`
Purpose: positive test for `.movsp` effects on unwind encoding, including duplicate/squashed frame-state representations. Important symbols are `duplicate` and `squash`, with expected exidx words `B09B9B80` and `9C808580`; integration is optimization/canonicalization of unwind state; risk is byte-level fragility.

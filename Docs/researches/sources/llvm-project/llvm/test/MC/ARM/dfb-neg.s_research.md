# Research: sources/llvm-project/llvm/test/MC/ARM/dfb-neg.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/dfb-neg.s`
Purpose: negative coverage for the `dfb` instruction when `full-data-barrier` is disabled. It distinguishes feature-missing rejection from malformed operand rejection (`dfb sy`, `dfb #0`), integrating assembler feature checks with syntax validation; risk is that it covers only Cortex-R52/R52+ and a small invalid-syntax set.

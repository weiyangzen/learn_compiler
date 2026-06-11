# Research: sources/llvm-project/llvm/test/MC/ARM/eh-directive-movsp-diagnostics.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/eh-directive-movsp-diagnostics.s`
Purpose: validates `.movsp` misuse diagnostics: missing `.fnstart`, illegal placement, forbidden `sp/pc`, missing constant syntax, and bad register operands. Important symbols are `false_start`, `beyond_saving`, `sp_invalid`, `pc_invalid`, `constant_required`, `constant_constant`, and `register_required`; integration is EH prologue-state parser validation; risk is wording brittleness.

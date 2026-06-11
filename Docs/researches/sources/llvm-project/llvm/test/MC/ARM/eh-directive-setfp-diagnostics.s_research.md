# Research: sources/llvm-project/llvm/test/MC/ARM/eh-directive-setfp-diagnostics.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/eh-directive-setfp-diagnostics.s`
Purpose: checks `.setfp` ordering and operand validation. Important failures are missing `.fnstart`, placement after `.handlerdata`, non-register frame pointer, non-`sp` stack pointer, and invalid second operand not equal to `sp` or latest FP; integration is EH frame-state parser validation; risk is narrow.

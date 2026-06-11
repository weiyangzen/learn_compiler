# Research: sources/llvm-project/llvm/test/MC/ARM/error-location-ldr-pseudo.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/error-location-ldr-pseudo.s`
Purpose: regression test for accurate error locations on invalid `ldr =expr` pseudo operands. Important symbol is `ldr r0, =(-undef)`; integration is post-parse expression validation with correct source location reporting; risk is tiny scope.

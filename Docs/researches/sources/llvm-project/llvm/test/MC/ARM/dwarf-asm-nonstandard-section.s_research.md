# Research: sources/llvm-project/llvm/test/MC/ARM/dwarf-asm-nonstandard-section.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/dwarf-asm-nonstandard-section.s`
Purpose: validates debug info generation when the only code lives in a nonstandard executable section (`foo`). Important symbol is label `b`; integration is section-agnostic debug address handling and correct relocations to custom executable sections; risk is format brittleness.

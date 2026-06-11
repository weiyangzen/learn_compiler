# Research: sources/llvm-project/llvm/test/MC/ARM/deprecated-v8.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/deprecated-v8.s`
Purpose: validates deprecation warnings that become active in ARMv8, plus suppression via `-no-deprecated-warn`. Important symbols are `setend`, legacy `mcr` barrier forms, and `it` cases that should not warn; integration role is warning policy by architecture/profile, not encoding; risk is diagnostic-text brittleness and limited opcode sampling.

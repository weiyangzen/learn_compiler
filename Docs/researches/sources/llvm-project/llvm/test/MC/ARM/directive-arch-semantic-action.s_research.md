# Research: sources/llvm-project/llvm/test/MC/ARM/directive-arch-semantic-action.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/directive-arch-semantic-action.s`
Purpose: checks that `.arch` changes immediately affect later semantic validation. Important symbols are `dsb` failing under `armv6`, succeeding after `.arch armv7`, and rejection of an invalid architecture name; integration is proof that directive parsing mutates active feature bits, not just output text; risk is minimal opcode variety.

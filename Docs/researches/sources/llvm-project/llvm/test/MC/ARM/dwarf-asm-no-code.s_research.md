# Research: sources/llvm-project/llvm/test/MC/ARM/dwarf-asm-no-code.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/dwarf-asm-no-code.s`
Purpose: ensures `-g` does not emit debug-info/range/aranges when the assembly has no code, only data. Important symbol is data label `a`; integration is suppression of meaningless code-address debug sections while still producing a line table shell; risk is narrow but clarifies no-code behavior.

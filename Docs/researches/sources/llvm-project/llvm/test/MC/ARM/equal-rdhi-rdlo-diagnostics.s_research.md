# Research: sources/llvm-project/llvm/test/MC/ARM/equal-rdhi-rdlo-diagnostics.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/equal-rdhi-rdlo-diagnostics.s`
Purpose: ensures multiply-long and DSP multiply-accumulate instructions reject equal `RdHi`/`RdLo` as unpredictable. Important symbols are `smlal*`, `smlald*`, `smlsld*`, `smull`, `umull`, `umlal`, and `umaal`; integration is operand semantic validation shared across ARM and Thumb; risk is exact wording dependence.

# Research: sources/llvm-project/llvm/test/MC/ARM/directive-word-diagnostics.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/directive-word-diagnostics.s`
Purpose: regression test that an invalid relocation variant inside `.word` reports only the intended error. Important symbol is `invalid(invalid) + 32`; integration is parser/error-recovery quality, specifically avoiding a spurious second diagnostic; risk is very narrow but valuable for UX stability.

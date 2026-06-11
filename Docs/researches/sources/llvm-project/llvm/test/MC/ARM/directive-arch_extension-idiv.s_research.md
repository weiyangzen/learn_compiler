# Research: sources/llvm-project/llvm/test/MC/ARM/directive-arch_extension-idiv.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/directive-arch_extension-idiv.s`
Purpose: tests enabling/disabling integer divide via `.arch_extension idiv` across ARM/Thumb and base architectures. Important symbols are `udiv` and `sdiv`, with separate diagnostics for ARMv6, v7, v7-M, and Thumbv6/v7; integration is feature legality differing by ISA mode; risk is exact diagnostic text depends on mode-specific wording.

# Research: sources/llvm-project/llvm/test/MC/ARM/directive-arch_extension-mp.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/directive-arch_extension-mp.s`
Purpose: validates `.arch_extension mp`/`nomp` and the `pldw` instruction. Important behavior is legality on v7/v7-M and rejection on v6 bases; integration is MP extension gating and architecture eligibility; risk is one-instruction sampling.

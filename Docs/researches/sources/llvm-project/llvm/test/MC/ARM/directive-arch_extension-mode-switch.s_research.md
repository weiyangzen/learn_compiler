# Research: sources/llvm-project/llvm/test/MC/ARM/directive-arch_extension-mode-switch.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/directive-arch_extension-mode-switch.s`
Purpose: ensures a manual feature toggle (`noidiv`) survives subsequent `.arm`/`.thumb` mode switches. Important symbols are paired `udiv` instructions in both modes; integration is state persistence between mode and feature state machines; risk is narrow but valuable regression coverage.

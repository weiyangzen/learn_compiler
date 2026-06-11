# Research: sources/llvm-project/llvm/test/MC/ARM/directive-arch-armv6-m.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/directive-arch-armv6-m.s`
Purpose: checks Thumb-only baseline `.arch armv6-m` handling. Important attribute is absence of `ARM_ISA_use` and presence of `THUMB_ISA_use=Thumb-1`; integration is profile-aware attribute emission; risk is no explicit mode-switch or instruction test inside this file.

# Research: sources/llvm-project/llvm/test/MC/ARM/directive-arch-armv6t2.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/directive-arch-armv6t2.s`
Purpose: checks `.arch armv6t2` normalization and Thumb-2 capability marking. Important attributes are `CPU_name=6T2` and `THUMB_ISA_use=Thumb-2`; integration is directive parsing with ISA capability emission; risk is no actual Thumb-2 instruction probe.

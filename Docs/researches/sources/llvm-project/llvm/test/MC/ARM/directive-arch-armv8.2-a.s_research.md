# Research: sources/llvm-project/llvm/test/MC/ARM/directive-arch-armv8.2-a.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/directive-arch-armv8.2-a.s`
Purpose: validates `.arch armv8.2-a` attribute defaults. Important outputs largely match v8-A metadata but with `CPU_name=8.2-A`; integration is architecture version parsing while keeping EABI `CPU_arch=ARM v8`; risk is no explicit v8.2-only instruction coverage.

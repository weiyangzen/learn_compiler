# Research: sources/llvm-project/llvm/test/MC/ARM/directive-arch-armv8m.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/directive-arch-armv8m.s`
Purpose: checks alias `.arch armv8m.base`, canonicalized to `.arch armv8-m.base`. Important attributes are `CPU_name=8-M.Baseline`, generic `CPU_arch=ARM v8`, microcontroller profile, and Thumb permission; integration is v8-M baseline metadata generation; risk is no distinction between baseline/mainline behavior beyond tags.

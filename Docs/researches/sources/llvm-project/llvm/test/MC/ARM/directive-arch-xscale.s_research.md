# Research: sources/llvm-project/llvm/test/MC/ARM/directive-arch-xscale.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/directive-arch-xscale.s`
Purpose: validates `.arch xscale` metadata emission. Important outputs are `CPU_arch=ARM v5TE` with Thumb-1 permission and `CPU_name=xscale`; integration is vendor arch alias support; risk is no xscale-specific instruction coverage.

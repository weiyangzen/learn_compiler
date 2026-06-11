# Research: sources/llvm-project/llvm/test/MC/ARM/directive-arch-iwmmxt.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/directive-arch-iwmmxt.s`
Purpose: validates `.arch iwmmxt` and the resulting WMMX attribute. Important outputs are `CPU_arch=ARM v5TE`, Thumb-1 permission, and `WMMX_arch=WMMXv1`; integration is non-core extension arch naming to EABI metadata; risk is no instruction tests for WMMX itself.

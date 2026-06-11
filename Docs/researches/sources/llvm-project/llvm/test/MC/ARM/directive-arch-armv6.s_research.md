# Research: sources/llvm-project/llvm/test/MC/ARM/directive-arch-armv6.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/directive-arch-armv6.s`
Purpose: verifies `.arch armv6` default attribute set with both ARM and Thumb-1 permitted. Important checks are `CPU_name=6`, `CPU_arch=ARM v6`, `ARM_ISA_use`, and `THUMB_ISA_use`; integration is canonical arch metadata generation; risk is no feature-extension sampling.

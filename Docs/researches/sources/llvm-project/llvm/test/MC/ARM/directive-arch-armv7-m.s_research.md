# Research: sources/llvm-project/llvm/test/MC/ARM/directive-arch-armv7-m.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/directive-arch-armv7-m.s`
Purpose: validates `.arch armv7-m` for microcontroller profile. Important outputs are `CPU_arch_profile=Microcontroller` and Thumb-2-only capability; integration is M-profile attribute selection; risk is no ARM-mode rejection check here.

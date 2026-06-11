# Research: sources/llvm-project/llvm/test/MC/ARM/directive-arch-armv7-a.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/directive-arch-armv7-a.s`
Purpose: checks `.arch armv7-a` emits application-profile ARMv7 defaults. Important attributes are `CPU_arch_profile=Application`, `ARM_ISA_use`, and `THUMB_ISA_use=Thumb-2`; integration is profile tagging for EABI consumers; risk is metadata-only scope.

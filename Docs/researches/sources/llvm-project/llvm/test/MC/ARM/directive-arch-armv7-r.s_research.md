# Research: sources/llvm-project/llvm/test/MC/ARM/directive-arch-armv7-r.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/directive-arch-armv7-r.s`
Purpose: checks `.arch armv7-r` attributes for real-time profile. Important tags are `CPU_arch_profile=Real-time`, `ARM_ISA_use`, and `THUMB_ISA_use=Thumb-2`; integration is profile-specific metadata; risk is again no instruction probe.

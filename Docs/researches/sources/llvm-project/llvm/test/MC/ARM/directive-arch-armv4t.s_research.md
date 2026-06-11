# Research: sources/llvm-project/llvm/test/MC/ARM/directive-arch-armv4t.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/directive-arch-armv4t.s`
Purpose: checks `.arch armv4t` normalization and its extra Thumb attribute. Important attributes are `CPU_name=4T`, `CPU_arch=ARM v4T`, `ARM_ISA_use`, and `THUMB_ISA_use=Thumb-1`; integration is alias/profile mapping into EABI metadata; risk is no instruction acceptance sampling.

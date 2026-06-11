# Research: sources/llvm-project/llvm/test/MC/ARM/directive-arch-armv6z.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/directive-arch-armv6z.s`
Purpose: validates the `armv6z` spelling normalizes to `armv6kz` and sets TrustZone-related attributes. Important checks are `CPU_name=6KZ`, `CPU_arch=ARM v6KZ`, `THUMB_ISA_use=Thumb-1`, and `Virtualization_use=TrustZone`; integration is alias expansion and security-extension metadata; risk is potential confusion from alias spelling if normalization rules change.

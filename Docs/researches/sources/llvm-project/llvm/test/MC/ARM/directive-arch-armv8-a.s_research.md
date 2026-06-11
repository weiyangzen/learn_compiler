# Research: sources/llvm-project/llvm/test/MC/ARM/directive-arch-armv8-a.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/directive-arch-armv8-a.s`
Purpose: validates `.arch armv8-a` defaults, including MP and virtualization tags. Important attributes are `CPU_arch=ARM v8`, application profile, `MPextension_use=Permitted`, and `Virtualization_use=TrustZone + Virtualization Extensions`; integration is richer v8 metadata emission; risk is still metadata-only.

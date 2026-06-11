# Research: sources/llvm-project/llvm/test/MC/ARM/directive-arch-armv4.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/directive-arch-armv4.s`
Purpose: validates `.arch armv4` round-tripping and default `.ARM.attributes` emission. Important checks are `CPU_name=4`, `CPU_arch=ARM v4`, `ARM_ISA_use=Permitted`, plus multiply instructions as a semantic sanity check; integration is directive-to-subtarget and attribute lowering; risk is sparse functional instruction coverage.

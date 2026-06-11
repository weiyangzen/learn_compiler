# Research: sources/llvm-project/llvm/test/MC/ARM/directive-arch-armv5.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/directive-arch-armv5.s`
Purpose: verifies `.arch armv5` maps to `CPU_arch=ARM v5T` in attributes while printing `.arch armv5`. Important config is asm/object dual-path checking via `llvm-mc` and `llvm-readobj`; integration is architecture-name normalization policy; risk is narrow coverage of one arch spelling.

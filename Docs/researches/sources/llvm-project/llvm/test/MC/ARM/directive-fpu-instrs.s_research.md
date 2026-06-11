# Research: sources/llvm-project/llvm/test/MC/ARM/directive-fpu-instrs.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/directive-fpu-instrs.s`
Purpose: ensures `.fpu neon` enables NEON/VFP instructions and that a later `.thumb` switch does not clear the FPU setting. Important instructions are `VAND`, `vldr`, `vmov q4,q11`; integration is persistent FPU feature state across mode changes; risk is success-only coverage with no object assertions.

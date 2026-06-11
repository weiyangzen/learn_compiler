# Research: sources/llvm-project/llvm/test/MC/ARM/directive-fpu-single-neon-fp16.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/directive-fpu-single-neon-fp16.s`
Purpose: checks `.fpu neon-fp16` maps to `FP_arch=VFPv3`. Integration is legacy-name normalization; risk is that NEON/FP16 side effects beyond FP_arch are not inspected.

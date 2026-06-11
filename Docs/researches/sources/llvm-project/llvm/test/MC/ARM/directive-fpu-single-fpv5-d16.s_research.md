# Research: sources/llvm-project/llvm/test/MC/ARM/directive-fpu-single-fpv5-d16.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/directive-fpu-single-fpv5-d16.s`
Purpose: checks `.fpu fpv5-d16` maps to `ARMv8-a FP-D16`. Integration is name normalization where ARMv8 FP tags subsume fpv5 variants; risk is potential surprise unless cross-read with the rest of the FPU mapping tests.

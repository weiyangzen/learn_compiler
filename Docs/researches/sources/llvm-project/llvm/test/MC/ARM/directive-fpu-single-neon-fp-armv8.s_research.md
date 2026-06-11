# Research: sources/llvm-project/llvm/test/MC/ARM/directive-fpu-single-neon-fp-armv8.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/directive-fpu-single-neon-fp-armv8.s`
Purpose: verifies `.fpu neon-fp-armv8` still reports `FP_arch=ARMv8-a FP`. Integration is separation between FP_arch and Advanced_SIMD tagging in these tests; risk is that NEON-specific attributes are not asserted here.

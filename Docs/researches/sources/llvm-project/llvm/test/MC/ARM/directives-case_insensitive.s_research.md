# Research: sources/llvm-project/llvm/test/MC/ARM/directives-case_insensitive.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/directives-case_insensitive.s`
Purpose: confirms ARM directives are case-insensitive and normalize to lowercase canonical output. Important symbols include uppercase forms of data, mode, unwind, arch, CPU, EABI, thumb-set, inst, FPU, TLSDESCSEQ, and OBJECT_ARCH directives; integration is parser normalization and pretty-print behavior; risk is success-only coverage.

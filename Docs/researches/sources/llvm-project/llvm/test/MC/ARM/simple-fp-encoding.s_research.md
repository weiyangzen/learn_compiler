# Research: sources/llvm-project/llvm/test/MC/ARM/simple-fp-encoding.s

Source group: `group-006909-b78c77b60b9a`
Grouped report: `Docs/researches/groups/group-006909-b78c77b60b9a_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/simple-fp-encoding.s`
Extensive ARM-mode VFP/NEON floating-point encoding test under Cortex-A8 Darwin. It spans arithmetic, compares, conversions, register transfers (`vmov`, `vmrs`, `vmsr`), loads/stores, block transfers, fixed-point conversions, conditional forms, and immediate constant encodings in both VFP and NEON aliases. This file is effectively a broad regression suite for classic ARM VFP syntax and is valuable as a study catalogue of scalar FP encodings.

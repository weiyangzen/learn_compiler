# Research: sources/llvm-project/llvm/test/MC/ARM/arm-v8.1m-check-mve-extension.s

Source group: `group-006903-a84790245c15`
Grouped report: `Docs/researches/groups/group-006903-a84790245c15_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/arm-v8.1m-check-mve-extension.s`
Purpose: minimal acceptance test that `.arch_extension mve.fp` enables an MVE FP vector instruction. Important symbols/config: `thumbv8.1m.main-none-eabi`, `.arch_extension mve.fp`, `vsub.f32 q0, q0, q1`; integration role: assembler architecture-extension plumbing; study note: this file is intentionally tiny because the feature toggle is the only thing under test.

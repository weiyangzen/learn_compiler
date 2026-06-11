# Research: sources/llvm-project/llvm/test/MC/AArch64/FP8/directive-arch-negative.s

Source group: `group-006711-69bc08f613b3`
Grouped report: `Docs/researches/groups/group-006711-69bc08f613b3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/FP8/directive-arch-negative.s`
Purpose: negative test for `.arch` feature toggling around FP8-related subfeatures. Important configuration flips `+fp8`, `+faminmax`, `+fp8fma`, `+ssve-fp8fma`, `+fp8dot2`, `+fp8dot4`, `+lut`, and `+sme-lutv2` off again before emitting one instruction from each class, expecting feature-required errors. Dependencies/integration: `llvm-mc` asm output with `FileCheck`. Risks/study notes: this is about directive-driven feature state, not opcode syntax.

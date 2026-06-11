# Research: sources/llvm-project/llvm/test/MC/ARM/neon-complex.s

Source group: `group-006907-a657d6f9b833`
Grouped report: `Docs/researches/groups/group-006907-a657d6f9b833_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/neon-complex.s`
Purpose: feature-gated regression for Armv8.3-A NEON complex arithmetic: `vcmla` and `vcadd`, both vector and indexed-lane forms, across FP16/FP32, valid/invalid rotations, and valid/invalid lane indices. Dependencies/integration: it cross-tests ARM vs Thumb, `+/-neon`, `+/-fullfp16`, and v8.2A vs v8.3A to pin diagnostic precedence; the main risk is target-feature interaction, especially where Q-register forms can also suggest MVE FP notes on older architectures.

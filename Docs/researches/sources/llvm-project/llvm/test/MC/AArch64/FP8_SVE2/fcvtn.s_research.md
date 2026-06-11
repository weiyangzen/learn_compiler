# Research: sources/llvm-project/llvm/test/MC/AArch64/FP8_SVE2/fcvtn.s

Source group: `group-006712-011eff3faa1b`
Grouped report: `Docs/researches/groups/group-006712-011eff3faa1b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/FP8_SVE2/fcvtn.s`
Positive regression for pair-list narrowing instructions from `{zN.h,zN+1.h}` or `{zN.s,zN+1.s}` into `z?.b`. The test covers all four opcodes and uses `z0/z1` and `z30/z31` pairs to exercise both low and high even-start register cases. It integrates MC encoding/decoding of list operands and feature gating; risk is tuple-list canonicalization or even-register constraint regressions.

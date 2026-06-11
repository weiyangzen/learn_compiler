# Research: sources/llvm-project/llvm/test/MC/ARM/neon-vcvt-fp16.s

Source group: `group-006908-315ad755b6f6`
Grouped report: `Docs/researches/groups/group-006908-315ad755b6f6_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/neon-vcvt-fp16.s`
Purpose: feature-gating and encoding test for half-float conversion instructions `vcvtt` and `vcvtb` between `f16` and `f32`. Important symbols/config: `RUN` uses `cortex-r7` expecting success and `cortex-r5` under `not llvm-mc` expecting `instruction requires: half-float conversions`; `CHECK-FP16` and `CHECK-NOFP16` split success vs diagnostic expectations. Dependencies/integration: validates CPU-feature predicates and diagnostic text for FP16 conversion support. Risks/study notes: concise but high-signal because it tests both encoding and architecture gating; only scalar `s` register forms are present.

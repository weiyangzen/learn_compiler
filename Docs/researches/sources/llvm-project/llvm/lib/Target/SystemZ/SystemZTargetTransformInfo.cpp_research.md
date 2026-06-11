# Research: sources/llvm-project/llvm/lib/Target/SystemZ/SystemZTargetTransformInfo.cpp

Source group: `group-006598-69e90d4573a8`
Grouped report: `Docs/researches/groups/group-006598-69e90d4573a8_research.md`

## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZTargetTransformInfo.cpp`
- Purpose: implements the SystemZ target cost model and optimization heuristics used by LLVM IR/vectorization/inlining passes.
- Important symbols/config: helpers like `isUsedAsMemCpySource`, `countNumMemAccesses`, `isFoldableRMW`, `isFoldableLoad`, plus many `SystemZTTIImpl` overrides for immediates, arithmetic, casts, memory ops, shuffles, reductions, unrolling, prefetching, and register properties.
- Dependencies/integration: depends heavily on `SystemZSubtarget`, `SystemZTargetLowering`, `SystemZInstrInfo`, generic `BasicTTIImpl`, and IR analyses like `Loop`, `ScalarEvolution`, and intrinsic inspection.
- Risks: heuristics are architecture-feature-sensitive and branch on many subtarget predicates (`hasVector*`, `hasMiscellaneousExtensions*`, `hasLoadStoreOnCond2`); mistakes here skew optimizer decisions rather than causing direct codegen failures, making regressions subtle.
- Study notes: this is the densest policy file in the subset. Focus first on immediate-cost rules, vector legalization assumptions, foldable load/store patterns, and the unroll/prefetch heuristics because they encode backend-specific performance beliefs.

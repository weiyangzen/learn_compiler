# Research: sources/llvm-project/llvm/lib/Transforms/Scalar/LowerAtomicPass.cpp

Source group: `group-006679-68dccccb0c11`
Grouped report: `Docs/researches/groups/group-006679-68dccccb0c11_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Scalar/LowerAtomicPass.cpp`
- Purpose: lowers atomic operations to non-atomic form for environments known to be non-preemptible. This is a semantic-lowering pass, not an optimization.
- Important symbols: `runOnBasicBlock()` pattern-matches fences, `atomicrmw`, `cmpxchg`, atomic loads, and atomic stores. `LowerFenceInst()` deletes fences; atomic loads/stores are converted by setting ordering to `NotAtomic`; compound atomics delegate to `lowerAtomicCmpXchgInst()` and `lowerAtomicRMWInst()`.
- Key dependencies: only basic IR classes plus `Transforms/Utils/LowerAtomic.h` for lowering helpers. No analysis is consulted.
- Integration role: exposed as new PM `LowerAtomicPass` and legacy `LowerAtomicLegacyPass`; the legacy wrapper explicitly does not skip `optnone` because lowering is required for correctness in the target environment.
- Risks: correctness depends entirely on the “known non-preemptible environment” precondition. This pass erases synchronization semantics globally within a function, so applying it in the wrong pipeline/target context would be a major semantic bug.
- Study notes: implementation is intentionally tiny; the real semantic weight lives in the pass contract, not the code complexity.

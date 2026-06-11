# Research: sources/llvm-project/llvm/unittests/Support/ReverseIterationTest.cpp

Source group: `group-007260-32ae7a2e07aa`
Grouped report: `Docs/researches/groups/group-007260-32ae7a2e07aa_research.md`

## `sources/llvm-project/llvm/unittests/Support/ReverseIterationTest.cpp`
- Purpose: validates the `ReverseIteration` helper’s interaction with `DenseMap`, especially the “reverse if key type is pointer-like” policy.
- Important symbols/config: `detail::IsPointerLike`, `shouldReverseIterate<T>()`, custom `DenseMapInfo<PtrLikeInt*>`.
- Dependencies: `llvm/Support/ReverseIteration.h`, `DenseMap`, `DenseMapInfo`, `STLExtras::zip`, gtest.
- Integration role: protects deterministic iteration order logic used when LLVM wants pointer-keyed maps to traverse in reverse insertion/storage order for stability/testing.
- Risks: tests depend on the currently observed `DenseMap` bucket iteration order (`IterKeys` arrays). Any internal hashing/layout change will require updating expectations even if public semantics are acceptable.
- Study notes: this is more about iteration-policy wiring than `DenseMap` correctness itself.

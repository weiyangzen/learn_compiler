# Research: sources/llvm-project/llvm/unittests/SandboxIR/UtilsTest.cpp

Source group: `group-007256-71b859ae3bee`
Grouped report: `Docs/researches/groups/group-007256-71b859ae3bee_research.md`

## `sources/llvm-project/llvm/unittests/SandboxIR/UtilsTest.cpp`
- Purpose: tests `sandboxir::Utils` helpers for memory-location extraction, pointer-distance reasoning, expected-value/type derivation, bit-width queries, and base-pointer grouping.
- Important symbols: `UtilsTest` fixture; `memoryLocationGetOrNone`, `getPointerDiffInBytes`, `atLowerAddress`, `getExpectedValue`, `getExpectedType`, `getNumBits`, `getMemInstructionBase`.
- Dependencies: LLVM analyses (`DominatorTree`, `TargetLibraryInfo`, `BasicAAResult`, `AAResults`, `LoopInfo`, `ScalarEvolution`, `AssumptionCache`) plus SandboxIR wrappers.
- Integration role: bridges SandboxIR objects to analysis-heavy LLVM utilities; especially relevant for memory dependence, vectorization-style address reasoning, and instruction classification.
- Risks: pointer-difference tests only exercise structured GEP/load cases with `float`; behavior for opaque/non-affine pointer arithmetic is not covered here.
- Study notes: `GetExpected` shows helper intent clearly: stores map to stored value, returns map to return value, and void returns yield `nullptr`.

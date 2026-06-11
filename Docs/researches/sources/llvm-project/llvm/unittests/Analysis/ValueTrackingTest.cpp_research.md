# Research: sources/llvm-project/llvm/unittests/Analysis/ValueTrackingTest.cpp

Source group: `group-007230-3c860c1e9d1a`
Grouped report: `Docs/researches/groups/group-007230-3c860c1e9d1a_research.md`

## `sources/llvm-project/llvm/unittests/Analysis/ValueTrackingTest.cpp`
- Purpose: broad regression suite for `llvm/Analysis/ValueTracking.h`, using parsed IR snippets to validate value reasoning, poison/undef propagation, known bits/ranges/alignment, FP class inference, select-pattern recognition, and pointer/allocation discovery.
- Important symbols: `ValueTrackingTest` parses a module and caches `%A`, `%A2..%A7`, `%CxtI..%CxtI3`; specialized fixtures `MatchSelectPatternTest`, `ComputeKnownBitsTest`, and `ComputeKnownFPClassTest` wrap common assertions. Helpers `findInstructionByName{OrNull}` are central to locating named IR values.
- Dependencies: `ValueTracking`, `AssumptionCache`, `FloatingPointPredicateUtils`, `ConstantRange`, `DominatorTree`, `KnownBits`, `KnownFPClass`, `AsmParser`, and `Transforms/Utils/Local`; almost every test is assembly-string driven and depends on `DataLayout`, `AssumptionCache`, and sometimes dominance context.
- Integration role: this file is effectively the semantic contract for many optimizer-facing queries such as `matchSelectPattern`, `computeKnownBits`, `ComputeNumSignBits`, `impliesPoison`, `propagatesPoison`, `canCreatePoison`, `getKnownAlignment`, `computeConstantRange`, `isBytewiseValue`, and `findAllocaForValue`.
- Risks/limits visible in tests: several cases document intentional conservatism (`SPF_UNKNOWN`, recursion-depth cutoffs, shuffle/undef bailouts, non-canonical IR giving only minimal facts). Many assertions depend on exact poison/NaN/zero-sign semantics, so IR or FMF rule changes will break large portions of the suite.
- Study notes: the file is organized by query family, not by IR feature. The most important clusters are select/min-max matching, poison reasoning, `KnownBits` over arithmetic/range metadata/GEPs/absolute symbols, and `KnownFPClass` over attributes, intrinsics, and PHIs.

# Research: sources/llvm-project/llvm/unittests/Support/BranchProbabilityTest.cpp

Source group: `group-007256-71b859ae3bee`
Grouped report: `Docs/researches/groups/group-007256-71b859ae3bee_research.md`

## `sources/llvm-project/llvm/unittests/Support/BranchProbabilityTest.cpp`
- Purpose: validates normalized fixed-denominator branch probability representation, comparisons, arithmetic, complements, scaling, inverse scaling, normalization, and brute-force numeric correctness.
- Important symbols: `BranchProbability` alias `BP`, custom `PrintTo`, `getZero/getOne/getUnknown`, `scale`, `scaleByInverse`, `normalizeProbabilities`.
- Dependencies: `BranchProbability.h`, `raw_ostream`, `gtest`.
- Integration role: provides the numerical contract for branch-likelihood math consumed by profile-guided and static heuristics.
- Risks: brute-force tables lock in exact arithmetic behavior and rounding; this is good for regressions but brittle against intended algorithm changes.
- Study notes: the `scaleBruteForce` table is the strongest evidence of careful overflow-avoidance logic in the underlying implementation.

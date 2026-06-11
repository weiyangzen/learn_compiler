# Research: sources/llvm-project/llvm/unittests/CodeGen/GlobalISel/KnownBitsVectorTest.cpp

Source group: `group-007232-0bcfedf41c11`
Grouped report: `Docs/researches/groups/group-007232-0bcfedf41c11_research.md`

## `sources/llvm-project/llvm/unittests/CodeGen/GlobalISel/KnownBitsVectorTest.cpp`
- Purpose: vector counterpart to the scalar known-bits tests, verifying that vector analysis tracks only bits common to all elements.
- Key symbols: tests cover `signBitIsZero`, `isKnownToBeAPowerOfTwo`, and metadata-driven known-zero reasoning on vector loads/extensions/build-vectors; comments explicitly state many cases are copied from scalar tests but interpreted as common-element facts.
- Dependencies/integration/risks/study notes: depends on the same `GISelValueTracking` machinery but highlights a major semantic constraint: non-splat vectors often lose precision because per-lane differences collapse to intersection-only knowledge; the TODO on vector shift amounts marks an analysis gap still visible in tests.

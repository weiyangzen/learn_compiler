# Research: sources/llvm-project/llvm/unittests/ADT/BitVectorTest.cpp

Source group: `group-007221-9c686df84110`
Grouped report: `Docs/researches/groups/group-007221-9c686df84110_research.md`

## `sources/llvm-project/llvm/unittests/ADT/BitVectorTest.cpp`
- Purpose: shared test suite for both `BitVector` and `SmallBitVector`, exercising dense dynamic bitset behavior across small- and heap-backed representations.
- Important symbols: typed fixture `BitVectorTest<TypeParam>`, search APIs (`find_first/last/next/prev`, unset variants, range-restricted variants), bitwise compound ops, subset/common tests, shift operators, range set/reset, iterators including bidirectional and reverse traversal, `DenseSet` integration, `apply`, push/pop back, move/copy, and mixed big/small-mode cases.
- Dependencies: `llvm/ADT/BitVector.h`, `DenseSet`, `STLExtras`, `SmallBitVector`, `gtest`.
- Integration role: defines the semantic parity expected between `BitVector` and `SmallBitVector`, while also documenting known behavioral divergence in some mixed-size compound operations via commented `FIXME`s.
- Risks: representation-dependent behavior matters here; the file explicitly checks small-mode assumptions and notes discrepancies between the two types. Iterator decrement edge cases and size propagation across mixed operations are especially sensitive.
- Study notes: `TrivialOperation`, `SimpleFindOps*`, `MixedBigSmall`, and `Iterators` are the best overview sections. The `FIXME` comments are important if investigating compatibility bugs.

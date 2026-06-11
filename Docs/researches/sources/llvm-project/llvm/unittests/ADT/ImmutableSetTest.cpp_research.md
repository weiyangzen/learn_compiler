# Research: sources/llvm-project/llvm/unittests/ADT/ImmutableSetTest.cpp

Source group: `group-007222-59f8c9ff1faa`
Grouped report: `Docs/researches/groups/group-007222-59f8c9ff1faa_research.md`

## `sources/llvm-project/llvm/unittests/ADT/ImmutableSetTest.cpp`
- Purpose: validates persistent set add/remove/contains/iteration behavior and non-canonicalized factory optimization.
- Important symbols: `ImmutableSet<T>::Factory`; callback-like `MyIter` fixture helper; tests for `canonicalize=false` using root-pointer identity.
- Dependencies/integration: uses factory methods `add` and `remove` returning new set roots rather than mutating in place.
- Risks/study notes: the root-pointer identity checks are significant: when canonicalization is disabled, no-op add/remove should preserve the same root pointer, which is an implementation-sensitive optimization contract.

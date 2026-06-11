# Research: sources/llvm-project/llvm/unittests/Analysis/PhiValuesTest.cpp

Source group: `group-007228-0f7e6e719d23`
Grouped report: `Docs/researches/groups/group-007228-0f7e6e719d23_research.md`

## `sources/llvm-project/llvm/unittests/Analysis/PhiValuesTest.cpp`
- Purpose: tests `PhiValues` as a cached “reachable incoming concrete values” summary over direct and transitive PHI graphs.
- Important symbols: `PhiValues PV`, `PhiValues::ValueSet`, `getValuesForPhi`, and `invalidateValue`; the second test covers dependency propagation through PHI-of-PHI inputs.
- Dependencies/configuration: built entirely with manual IR construction; no analysis dependencies beyond core IR classes.
- Integration role: verifies that clients can cache PHI value sets but still recover correctness when uses are replaced, incoming edges are changed, or upstream PHIs are deleted.
- Risks: correctness relies on explicit invalidation by the caller; the tests demonstrate this contract rather than automatic tracking.
- Study notes: `DependentPhi` is the useful case for understanding invalidation granularity: changing `Phi1` must refresh `Phi3`, but unrelated `Phi2` state should remain stable until it becomes an incoming dependency.

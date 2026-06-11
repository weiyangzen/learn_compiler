# Research: sources/llvm-project/llvm/unittests/ProfileData/ItaniumManglingCanonicalizerTest.cpp

Source group: `group-007254-fd9ac9574372`
Grouped report: `Docs/researches/groups/group-007254-fd9ac9574372_research.md`

## `sources/llvm-project/llvm/unittests/ProfileData/ItaniumManglingCanonicalizerTest.cpp`
- Purpose: validates equivalence-class construction and canonicalization for Itanium manglings, including type/name/encoding fragment remaps, namespace aliasing, substitutions, recursive equivalences, and known unsupported forward-template-reference cases.
- Important symbols/config: local data model `Equivalence`, `EquivalenceClass`, `Testcase`; helpers `getTestcases`, `getForwardTemplateReferenceTestcases`, and templated `testTestcases<CanonicalizeFirst>`. Uses `ItaniumManglingCanonicalizer::addEquivalence`, `canonicalize`, `lookup`, and error enum `EquivalenceError`.
- Integration role, risks, study notes: this defines expected remapping semantics consumed by symbol-remapping/profile compatibility layers. Tests highlight ordering sensitivity (`ManglingAlreadyUsed`), invalid fragment rejection, ctor/dtor non-equivalence, array-bound distinctions, and the deliberate gap around forward template references. Good file to read alongside the remapping reader tests.

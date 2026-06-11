# Research: sources/llvm-project/llvm/unittests/Transforms/Vectorize/SandboxVectorizer/VecUtilsTest.cpp

Source group: `group-007271-5f24d0aaefa7`
Grouped report: `Docs/researches/groups/group-007271-5f24d0aaefa7_research.md`

## `sources/llvm-project/llvm/unittests/Transforms/Vectorize/SandboxVectorizer/VecUtilsTest.cpp`
- Purpose: covers `sandboxir::VecUtils` helpers for vector lane/type reasoning, memory consecutiveness, pack/unpack recognition, scalar-type unification, and lane enumeration; test fixture supplies `ScalarEvolution`, `DataLayout`, and SandboxIR wrappers.
- Coverage/integration: validates `getNumElements`, `getElementType`, `areConsecutive` across scalar/vector/mixed loads and odd GEP element types, `getNumLanes`, `getWideType`, `getCombinedVectorTypeFor`, CFG-order helpers like `getLowest`/`getLastPHIOrSelf`, common-scalar-type detection, power-of-two flooring, `matchPack`, `unpack`, and `enumerateLanes`; study note is that many assertions are debug-only contract checks, so these tests double as API precondition documentation.

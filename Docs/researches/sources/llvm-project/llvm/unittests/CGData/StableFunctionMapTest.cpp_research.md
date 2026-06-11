# Research: sources/llvm-project/llvm/unittests/CGData/StableFunctionMapTest.cpp

Source group: `group-007231-bfd69e079a43`
Grouped report: `Docs/researches/groups/group-007231-bfd69e079a43_research.md`

## `sources/llvm-project/llvm/unittests/CGData/StableFunctionMapTest.cpp`
- Purpose: tests the in-memory stable-function map’s naming, insertion, merge, and finalize filtering logic.
- Important symbols: `StableFunctionMap`, `StableFunction`, `getIdOrCreateForName`, `merge`, `finalize`, `SizeType`.
- Dependencies: gmock matchers are used heavily for map/content assertions.
- Integration role: validates the pre-serialization semantics that identify potentially mergeable functions.
- Risks: `finalize()` aggressively drops entries deemed non-mergeable or redundant; tests only cover a few mismatch patterns.
- Study notes: hash collisions are expected and meaningful here; mergeability is refined later by instruction-count and operand-hash compatibility.

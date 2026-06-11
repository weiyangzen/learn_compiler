# Research: sources/llvm-project/llvm/unittests/Analysis/MemoryBuiltinsTest.cpp

Source group: `group-007228-0f7e6e719d23`
Grouped report: `Docs/researches/groups/group-007228-0f7e6e719d23_research.md`

## `sources/llvm-project/llvm/unittests/Analysis/MemoryBuiltinsTest.cpp`
- Purpose: a narrow semantic regression test for `MemoryBuiltins.h` around `allocsize` attributes.
- Important symbols: `isAllocLikeFn` and `isAllocationFn` are both expected to return false for a function that merely carries `allocsize`; the test constructs the callee and `CallInst` manually.
- Dependencies/configuration: uses only core IR building APIs plus `Attribute::getWithAllocSizeArgs`.
- Integration role: protects an important alias/optimization boundary: “pointer has sized storage” metadata must not automatically reclassify arbitrary functions as malloc-like allocation builtins.
- Risks: tiny coverage footprint; this only checks the negative case and leaves future positive generalization explicitly marked by the `FIXME`.
- Study notes: useful when auditing optimizer assumptions around custom allocators or annotated library functions.

# Research: sources/llvm-project/llvm/unittests/Analysis/GlobalsModRefTest.cpp

Source group: `group-007226-df25b03a6d9c`
Grouped report: `Docs/researches/groups/group-007226-df25b03a6d9c_research.md`

## `sources/llvm-project/llvm/unittests/Analysis/GlobalsModRefTest.cpp`
Purpose: verifies `GlobalsAAResult::analyzeModule` respects explicit memory-effect attributes even on `optnone` functions.

- Important symbols: `GlobalsAAResult::analyzeModule`, `getMemoryEffects`, `MemoryEffects::unknown/none/readOnly`.
- Dependencies: `GlobalsModRef`, `CallGraph`, `TargetLibraryInfo`, parsed IR, `Triple`.
- Integration role: confirms module-level globals AA reports `unknown` for plain `optnone`, `none` for `optnone readnone`, and `readOnly` for `optnone readonly`.
- Risks: narrow scope; it does not exercise alias graph structure, only attribute propagation. Still useful because `optnone` can accidentally suppress optimizations but should not erase semantic attributes.
- Study note: the test constructs `TargetLibraryInfo` manually and feeds a real `CallGraph` because `analyzeModule` expects both.

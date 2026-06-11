# Research: sources/llvm-project/llvm/unittests/ExecutionEngine/Orc/ResourceTrackerTest.cpp

Source group: `group-007243-8ace3073bd55`
Grouped report: `Docs/researches/groups/group-007243-8ace3073bd55_research.md`

## `sources/llvm-project/llvm/unittests/ExecutionEngine/Orc/ResourceTrackerTest.cpp`
- Purpose: deep behavioral testing of `ResourceTracker` and `ResourceManager` interactions before, during, and after materialization, plus explicit tracker transfer and `JITDylib::clear`.
- Important symbols: templated `SimpleResourceManager` records `ResourceKey -> ResourceT`, exposes customizable remove/transfer handlers, and registers with `ExecutionSession`; tests manipulate `SimpleMaterializationUnit`, `MaterializationResponsibility`, and tracker lifetimes.
- Dependencies: ORC core/resource APIs, `OrcTestCommon`, `Shared/OrcError.h`.
- Integration role: specifies how ORC must remove symbols, invalidate materialization responsibilities, propagate tracker defunct state, and merge resource ownership on transfer.
- Risks: semantics are subtle and lock-sensitive; the custom manager sometimes mutates state under `runSessionLocked`, which mirrors real manager expectations.
- Study notes: the most instructive cases are removal while materializing and transfer while materializing, because they show `withResourceKeyDo` observing tracker rebinding.

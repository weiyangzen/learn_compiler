# Research: sources/llvm-project/llvm/unittests/ExecutionEngine/Orc/OrcTestCommon.cpp

Source group: `group-007243-8ace3073bd55`
Grouped report: `Docs/researches/groups/group-007243-8ace3073bd55_research.md`

## `sources/llvm-project/llvm/unittests/ExecutionEngine/Orc/OrcTestCommon.cpp`
- Purpose: shared implementation for ORC unit-test helpers.
- Important symbols: static `OrcNativeTarget::NativeTargetInitialized`, `ModuleBuilder` constructor, `CoreAPIsBasedStandardTest::OverridableDispatcher::dispatch`, `makeEPC`.
- Dependencies: declarations from `OrcTestCommon.h`.
- Integration role: centralizes lazy native-target initialization, module construction with optional triple, and construction of a test `ExecutorProcessControl` using an overridable task dispatcher.
- Risks: `makeEPC` always uses `UnsupportedExecutorProcessControl`, so tests relying on real EPC functionality must provide their own setup.
- Study notes: `DispatchOverride` is the main hook that lets tests intercept task execution without reimplementing full `ExecutionSession` setup.

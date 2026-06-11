# Research: sources/llvm-project/llvm/unittests/ExecutionEngine/Orc/CoreAPIsTest.cpp

Source group: `group-007242-bfb735f98d17`
Grouped report: `Docs/researches/groups/group-007242-bfb735f98d17_research.md`

## `sources/llvm-project/llvm/unittests/ExecutionEngine/Orc/CoreAPIsTest.cpp`
- Purpose: large behavioral test suite for core ORC concepts: `ExecutionSession`, `JITDylib`, lookup/materialization state machines, generators, aliases/reexports, dependency tracking, bootstrap symbols, and teardown/error paths.
- Important symbols/configuration: fixture `CoreAPIsStandardTest` comes from `OrcTestCommon.h`; tests repeatedly use `SimpleMaterializationUnit`, `MaterializationResponsibility`, `absoluteSymbols`, `symbolAliases`, `reexports`, `DefinitionGenerator`, `LookupState`, `ResourceTracker`, and `JITDylib::getDFSLinkOrder`.
- Dependencies: core ORC APIs, shared ORC errors, `llvm-config.h` for threading guards, `ScopeExit`, `thread`, `deque`, and LLVM test error matchers.
- Integration role: this is the main executable specification for ORC symbol lifecycle rules: when lookups complete, how weak/hidden/reexported symbols behave, what happens on failure, how generators suspend/resume lookups, and how bootstrap JITDylib symbols surface through the session.
- Risks / study notes: this file encodes many subtle invariants. High-value areas to study are `notifyResolved` vs `notifyEmitted`, persistence of failed side-effect-only symbols, removal semantics for unmaterialized/materializing/materialized symbols, auto-suspension of generators, and behavior when trackers/JITDylibs become defunct. Tests use both synchronous and threaded dispatch paths, but mostly through minimal fake materializers, so they specify protocol more than backend codegen behavior.

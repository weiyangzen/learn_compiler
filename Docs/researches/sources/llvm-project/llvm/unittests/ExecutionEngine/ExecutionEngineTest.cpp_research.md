# Research: sources/llvm-project/llvm/unittests/ExecutionEngine/ExecutionEngineTest.cpp

Source group: `group-007241-7c11835fea5d`
Grouped report: `Docs/researches/groups/group-007241-7c11835fea5d_research.md`

## `sources/llvm-project/llvm/unittests/ExecutionEngine/ExecutionEngineTest.cpp`
- **Purpose:** Tests `ExecutionEngine` global-mapping semantics and one symbol-lookup platform quirk.
- **Important symbols/configuration:** Fixture creates an interpreter-backed engine via `EngineBuilder`; `NewExtGlobal` creates external globals; tests cover forward/reverse mappings, clearing module mappings, automatic cleanup on GV destruction, and Darwin-specific underscore stripping in `RTDyldMemoryManager::getSymbolAddressInProcess`.
- **Dependencies:** `Interpreter`, `RTDyldMemoryManager`, IR building classes, `DynamicLibrary`, and GoogleTest.
- **Integration role:** Validates the bookkeeping layer around globals/symbol resolution shared by execution engines.
- **Risks:** Symbol lookup test is platform-conditional and intentionally encodes Darwin mangling behavior. Mapping tests assume current reverse-map semantics around duplicate names and address reuse.
- **Study notes:** Useful for understanding how `ExecutionEngine` tracks both `GlobalValue* -> address` and reverse address lookups.

# Research: sources/llvm-project/llvm/unittests/ExecutionEngine/Orc/OrcTestCommon.h

Source group: `group-007243-8ace3073bd55`
Grouped report: `Docs/researches/groups/group-007243-8ace3073bd55_research.md`

## `sources/llvm-project/llvm/unittests/ExecutionEngine/Orc/OrcTestCommon.h`
- Purpose: common test scaffolding for ORC unit tests.
- Important symbols: `CoreAPIsBasedStandardTest` with `ES`, `JD`, interned `Foo/Bar/Baz/Qux`, fixed `ExecutorAddr` values and `ExecutorSymbolDef`s; `UnsupportedExecutorProcessControl`; `OrcNativeTarget`; `SimpleMaterializationUnit`; `ModuleBuilder`; `DummyStruct`.
- Dependencies: ORC core/EPC/indirection APIs, LLVM IR APIs, gtest.
- Integration role: dramatically reduces test boilerplate and provides a safe fake EPC that aborts if unsupported runtime methods are used.
- Risks: the fake EPC returns success only for `disconnect`; accidental use of other EPC features becomes a hard failure. `SimpleMaterializationUnit` defaults `discard` to `llvm_unreachable`.
- Study notes: this header defines the testing idioms used across the directory, especially `SimpleMaterializationUnit` for hand-authored materialization flows.

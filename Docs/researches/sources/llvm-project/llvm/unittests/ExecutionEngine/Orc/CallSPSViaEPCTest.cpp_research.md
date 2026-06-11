# Research: sources/llvm-project/llvm/unittests/ExecutionEngine/Orc/CallSPSViaEPCTest.cpp

Source group: `group-007242-bfb735f98d17`
Grouped report: `Docs/researches/groups/group-007242-bfb735f98d17_research.md`

## `sources/llvm-project/llvm/unittests/ExecutionEngine/Orc/CallSPSViaEPCTest.cpp`
- Purpose: validates `CallSPSViaEPC.h` wrappers for invoking SPS-serialized wrapper functions through an `ExecutorProcessControl`.
- Important symbols: `voidWrapper` and `mainWrapper` are local C wrapper-function entrypoints; tests cover `SPSEPCCaller` and `SPSEPCCall` in async and sync forms, with `int32_t(SPSSequence<SPSString>)` as the nontrivial signature.
- Dependencies: `SelfExecutorProcessControl`, `WrapperFunction`, `ExecutorSymbolDef::fromPtr`, LLVM `Expected`/`Error`, and `std::promise`-based MSVC workaround types.
- Integration role: confirms that ORC’s EPC call path correctly serializes argument lists, dispatches local wrapper functions, and deserializes results for both bound and ad hoc calls.
- Risks / study notes: all calls use self-EPC, so transport behavior is only exercised in-process. The observable contract here is argument-count preservation for string vectors and clean success/error propagation.

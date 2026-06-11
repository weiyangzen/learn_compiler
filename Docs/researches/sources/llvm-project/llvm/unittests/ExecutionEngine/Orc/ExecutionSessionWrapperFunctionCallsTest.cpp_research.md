# Research: sources/llvm-project/llvm/unittests/ExecutionEngine/Orc/ExecutionSessionWrapperFunctionCallsTest.cpp

Source group: `group-007242-bfb735f98d17`
Grouped report: `Docs/researches/groups/group-007242-bfb735f98d17_research.md`

## `sources/llvm-project/llvm/unittests/ExecutionEngine/Orc/ExecutionSessionWrapperFunctionCallsTest.cpp`
- Purpose: validates `ExecutionSession` helper APIs for synchronous and asynchronous SPS wrapper invocation and registered JIT dispatch handlers.
- Important symbols: `addWrapper`, `addAsyncWrapper`, and `voidWrapper`; tests use `callSPSWrapper`, `callSPSWrapperAsync`, `wrapAsyncWithSPS`, `registerJITDispatchHandlers`, and `runJITDispatchHandler`.
- Dependencies: `ExecutionSession`, `SelfExecutorProcessControl`, `AbsoluteSymbols`, `ExecutorProcessControl`, MSVC promise workaround types, and explicit SPS input/output buffer serialization.
- Integration role: confirms the session can call wrapper-function entrypoints directly and can register symbol-tagged async dispatch handlers inside a `JITDylib`.
- Risks / study notes: the async non-void callback sets the promise in both error and success branches without `else`; with the current happy-path tests this is fine, but it is a pattern worth noticing. Manual SPS buffer assembly in the dispatch-handler test shows the low-level contract expected by the handler registry.

# Research: sources/llvm-project/llvm/unittests/ExecutionEngine/Orc/WrapperFunctionUtilsTest.cpp

Source group: `group-007244-73d5bacb14df`
Grouped report: `Docs/researches/groups/group-007244-73d5bacb14df_research.md`

## `sources/llvm-project/llvm/unittests/ExecutionEngine/Orc/WrapperFunctionUtilsTest.cpp`
- Purpose: tests ORC shared wrapper-function marshalling helpers for synchronous/asynchronous wrapper calls, buffer creation, return decoding, method wrapping, and out-of-band error propagation.
- Important symbols: `WrapperFunctionBuffer`, `WrapperFunctionCall::Create`, `WrapperFunction<...>::call/handle/handleAsync/callAsync`, `makeMethodWrapperHandler`, `ExecutorAddr`, `SPSEmpty`; helper wrappers `voidNoopWrapper`, `addWrapper`, `addMethodWrapper`, async variants, and `failingWrapper`.
- Dependencies: `WrapperFunctionUtils.h`, `FunctionExtras.h` for `unique_function`, LLVM error helpers, `gtest`, `<future>` for async synchronization in tests.
- Integration role: covers the ABI-adjacent RPC-style boundary used by ORC executor/client communication, verifying argument serialization, result transport, and async callback completion.
- Risks: tests validate behavior, not wire-format compatibility in detail; async tests block on `std::future`, so they only cover single-shot success paths; error path coverage is narrow and centered on out-of-band string errors.
- Study notes: compare `handle` vs `handleAsync`; method wrapping is exercised by passing `ExecutorAddr::fromPtr(&AddObj)` into a wrapper that expects `SPSExecutorAddr`.

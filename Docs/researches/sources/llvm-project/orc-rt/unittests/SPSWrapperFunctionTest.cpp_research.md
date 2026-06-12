# Research: sources/llvm-project/orc-rt/unittests/SPSWrapperFunctionTest.cpp

## Purpose
Tests `orc_rt::SPSWrapperFunction` as the bridge between typed C++ callbacks and raw ORC wrapper-function calls. It covers void calls, value-returning calls, macro-generated wrappers, transparent `Error`/`Expected` conversion, string spans, reference-qualified handler arguments, and method adapters.

## Important APIs/data structures
Uses `SPSWrapperFunction<Signature>::call` and `::handle`, `ORC_RT_SPS_WRAPPER`, `WrapperFunction::handleWithAsyncMethod`, `WrapperFunction::handleWithSyncMethod`, `DirectCaller`, `ExecutorAddr`, `SPSString`, `SPSError`, and `SPSExpected`. A local `SPSOpCounter<N>` tag plus `SPSSerializationTraits` specialization verifies transparent conversion and move/copy counts for `OpCounter`.

## Control flow
Each test invokes a wrapper through `DirectCaller`, serializes arguments through SPS, lets a handler deserialize them, and returns either a serialized result or serialized error. The method tests pass an `Adder` pointer as `SPSExecutorAddr` and dispatch to sync or async member functions.

## Dependencies
Depends on ORC runtime wrapper, SPS serialization, move-only callbacks, `CommonTestUtils.h`, `DirectCaller.h`, and GoogleTest.

## Integration points
This validates the calling convention used by ORC runtime services and controller interfaces that expose functions as `orc_rt_WrapperFunction` entry points.

## Risks
Reference and span tests are sensitive to lifetime and move semantics. Error tests check nested `Expected<Error>` behavior, where unchecked errors or wrong transparent conversions could hide failures.

## Test/build signals
Built as an ORC runtime unit test. Passing signals that SPS wrapper serialization, return callbacks, and method adapters agree on ABI and error representation.

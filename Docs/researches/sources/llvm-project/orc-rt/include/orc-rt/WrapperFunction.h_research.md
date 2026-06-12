# Research: sources/llvm-project/orc-rt/include/orc-rt/WrapperFunction.h

## Purpose
Defines C++ convenience wrappers for ORC wrapper functions: RAII management of wrapper-function buffers plus templated call/handle helpers that serialize arguments, invoke handlers, and return serialized results.

## Important APIs and Data Structures
Important APIs are `WrapperFunctionBuffer`, `WrapperFunction::call`, `WrapperFunction::handle`, `WrapperFunction::handleWithAsyncMethod`, `WrapperFunction::handleWithSyncMethod`, `AsyncMethod`, `SyncMethod`, `StructuredYield`, and `ResultDeserializer`. The code wraps the C ABI types `orc_rt_WrapperFunctionBuffer`, `orc_rt_SessionRef`, and `orc_rt_WrapperFunctionReturn`.

## Control Flow
Call-side flow serializes arguments with a serializer, invokes a caller with argument bytes, checks for out-of-band errors, deserializes the result, and passes it to a result handler. Handler-side flow checks incoming errors, deserializes arguments, invokes a handler with a structured yield callback, serializes callback results, and returns bytes through the C ABI callback.

## Dependencies
Depends on the C wrapper-function header, callable-traits helpers, `Error`, `ExecutorAddress`, `bind`, and `move_only_function`. It is normally paired with `SPSWrapperFunction` serializers and direct or session-backed callers.

## Integration Points
This header is the common adapter used by SPS C-interface wrappers for memory, dylib, and native memory map services. Test helper `DirectCaller` uses it to invoke wrappers without a full transport.

## Risks
Risks include incorrect handler signatures, lifetime bugs around moved buffers, losing out-of-band errors, double-disposing released buffers, and type mismatches between SPS signatures and actual C++ handler arguments.

## Test and Build Signals
Build signals are successful template instantiation in SPSCI implementations and wrapper-function tests. Runtime signals include SPSWrapperFunctionBuffer serialization tests, direct-call SPSCI tests, and error-path tests for malformed argument/result buffers.

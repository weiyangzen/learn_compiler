# Research: sources/llvm-project/orc-rt/include/orc-rt/SPSWrapperFunction.h

## Purpose
Provides wrapper-function call and handler utilities for SimplePackedSerialization signatures.

## Important APIs/Data Structures
Defines `ORC_RT_SPS_WRAPPER`, `detail::WFSPSHelper`, `WrapperFunctionSPSSerializer<Ret(Args...)>`, and `SPSWrapperFunction<SPSSig>`. Special conversions handle `Error` and `Expected<T>` via serializable wrappers.

## Control Flow
Call paths serialize arguments through `SPSArgList`, invoke generic `WrapperFunction::call`, then deserialize results. Handle paths deserialize arguments, invoke the handler, serialize the result, and return through the wrapper return function.

## Dependencies
Depends on `Compiler.h`, `SimplePackedSerialization.h`, and `WrapperFunction.h`.

## Integration Points
Used by controller-service interface shims and the `ORC_RT_SPS_WRAPPER` macro to expose C ABI wrapper functions backed by C++ handlers.

## Risks
Serialization failure returns `std::nullopt`; callers must map that to wrapper errors through generic wrapper logic. The helper assumes out-of-band error buffers are not deserialized as regular SPS data.

## Test/Build Signals
Round-trip wrapper tests should cover normal values, `Error`, `Expected<T>`, serialization failure, and out-of-band errors.

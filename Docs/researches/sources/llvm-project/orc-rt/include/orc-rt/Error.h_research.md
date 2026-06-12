# Research: sources/llvm-project/orc-rt/include/orc-rt/Error.h

## Purpose
Implements ORC-RT's checked error and expected-value system, adapted from LLVM-style `Error`/`Expected`.

## Important APIs/Data Structures
Core types are `ErrorInfoBase`, `ErrorExtends`, `Error`, `Expected<T>`, `ErrorAsOutParameter`, `StringError`, and exception interop types when enabled. Helper APIs include `make_error`, `wrap`, `unwrap`, `handleErrors`, `handleAllErrors`, `consumeError`, `cantFail`, `toString`, and `runCapturingExceptions`.

## Control Flow
`Error` stores payload pointer plus checked bit; destruction aborts if failure is unchecked or unhandled. `Expected` stores either value or error and aborts if accessed/destroyed unchecked. Handlers are selected by callable traits and dynamic error type. Exception-enabled builds can convert thrown errors/exceptions back into `Error` or `Expected`.

## Dependencies
Depends on C API `CoreTypes.h` and generated `config.h`, `CallableTraitsHelper.h`, `Compiler.h`, `RTTI.h`, standard memory/string/type utilities, and optional `<exception>`.

## Integration Points
All fallible ORC-RT services and C API bridges use this type system. `orc_rt_ErrorRef` wrap/unwrap connects the C and C++ APIs.

## Risks
The checked-bit protocol is intentionally strict and aborts on misuse. `Expected<T>::isFailureOfType` references `isFailureOfType` on the payload, but `ErrorInfoBase` exposes `isA`; this path should be compile-checked. Pointer-bit packing assumes error payload alignment.

## Test/Build Signals
Compile tests should instantiate all handler forms. Runtime tests should cover unchecked aborts in debug-like modes, consuming success/failure, C wrap/unwrap, and exception capture when enabled.

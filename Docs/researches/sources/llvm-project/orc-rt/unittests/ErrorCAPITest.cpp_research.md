# Research: sources/llvm-project/orc-rt/unittests/ErrorCAPITest.cpp

## Purpose
Tests the C ABI for ORC-RT error creation, consumption, string conversion, and type IDs.

## Important APIs and Data Structures
Uses `orc-rt-c/Error.h`, C++ `Error`, `orc_rt_ErrorRef`, string-error C functions, wrapping/unwrapping helpers, and a custom C++ error type.

## Control Flow
Tests create success and failure refs, round-trip between C and C++ errors, query type IDs, consume errors, call `cantFail`, convert to strings, free messages, and compare C/C++ type identity.

## Dependencies
Depends on the C and C++ error headers, GoogleTest, and C string operations.

## Integration Points
Validates the ABI used by C clients and wrapper-function support code that transports errors across language boundaries.

## Risks
Risks include memory leaks for message strings, stale type IDs, double-consume mistakes, and fatal behavior in `cantFail` failure paths.

## Test and Build Signals
Signals are passing `ErrorCAPITest.*` cases, including death-test behavior where enabled.

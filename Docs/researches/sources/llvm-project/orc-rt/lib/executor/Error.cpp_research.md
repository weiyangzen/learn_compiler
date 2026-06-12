# Research: sources/llvm-project/orc-rt/lib/executor/Error.cpp

## Purpose
Implements ORC-RT C error API shims and core error allocation/free behavior.

## Important APIs and Data Structures
C ABI functions include `orc_rt_Error_getTypeId`, `orc_rt_Error_consume`, `orc_rt_Error_cantFail`, `orc_rt_Error_toString`, `orc_rt_Error_freeErrorMessage`, `orc_rt_StringError_getTypeId`, and `orc_rt_StringError_create`.

## Control Flow
C callers pass opaque error references. The implementation wraps/unwraps C++ `Error`, consumes or aborts on `cantFail`, converts messages to allocated C strings, and creates `StringError` instances from C strings.

## Dependencies
Depends on `orc-rt/Error.h`, `orc-rt-c/Error.h`, C string allocation, and system-error support.

## Integration Points
It is the bridge between C++ ORC-RT error handling and the public C ABI used by wrapper-function and runtime C clients.

## Risks
Risks include ownership mistakes for C strings or opaque refs, mismatched type IDs between C and C++, and fatal behavior for failed `cantFail` calls.

## Test and Build Signals
Signals are ErrorCAPITest, ErrorTest, and ErrorExceptionInteropTest coverage for wrapping, consuming, type IDs, messages, and death paths.

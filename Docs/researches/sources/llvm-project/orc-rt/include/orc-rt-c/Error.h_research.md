# Research: sources/llvm-project/orc-rt/include/orc-rt-c/Error.h

## Purpose
Declares the C interface for ORC-RT error values and string errors.

## Important APIs/Data Structures
Defines `orc_rt_ErrorSuccess`, `orc_rt_Error_TypeId`, and exported functions for type id lookup, consumption, `cantFail`, string conversion/freeing, string-error type id, and string-error creation.

## Control Flow
No implementation flow in this header. Function comments specify consuming behavior for `orc_rt_Error_consume` and `orc_rt_Error_toString`.

## Dependencies
Depends on `CoreTypes.h`, `ExternC.h`, and `Visibility.h` for opaque handles, C linkage, and exported ABI annotations.

## Integration Points
Bridges the C++ `orc_rt::Error` system to C callers. The declarations are expected to be implemented in the ORC-RT library and used by generated or controller-facing C APIs.

## Risks
The file has a TODO to explain ownership, so consumers must infer when an error or message is consumed. `orc_rt_Error_toString` comment references `LLVMDisposeErrorMessage`, while this header declares `orc_rt_Error_freeErrorMessage`, which may confuse callers.

## Test/Build Signals
Compile/link tests should ensure exported symbols exist. Runtime tests should verify consuming functions are not reused after call.

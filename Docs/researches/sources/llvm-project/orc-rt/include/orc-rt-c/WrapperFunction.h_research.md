# Research: sources/llvm-project/orc-rt/include/orc-rt-c/WrapperFunction.h

## Purpose
Defines the C ABI buffer and function signatures used for asynchronous ORC-RT wrapper calls.

## Important APIs/Data Structures
Core types are `orc_rt_WrapperFunctionBufferDataUnion`, `orc_rt_WrapperFunctionBuffer`, `orc_rt_WrapperFunctionReturn`, and `orc_rt_WrapperFunction`. Inline helpers allocate, copy, dispose, query data/size, check empty state, and represent out-of-band errors.

## Control Flow
Buffer state is encoded by `Size` and `Data.ValuePtr`: small inline storage, malloc-backed large storage, or out-of-band error when size is zero and pointer is non-null. Dispose frees large or error storage.

## Dependencies
Depends on `CoreTypes.h`, `ExternC.h`, C `assert`, integer, allocation, and string headers.

## Integration Points
Used by C++ wrapper abstractions, session controller calls, and C ABI wrapper functions. It is the serialized payload carrier for arguments and results.

## Risks
Ownership is manual: callers must dispose buffers exactly once when they own them. Accessors assert on out-of-band errors, so callers must check errors first. Allocation helpers do not handle malloc failure.

## Test/Build Signals
Compile checks validate inline functions. Runtime tests should cover small/large/error buffers, disposal, and wrapper call round trips.

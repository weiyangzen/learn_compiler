# Research: sources/llvm-project/orc-rt/unittests/WrapperFunctionBufferTest.cpp

## Purpose
Tests `orc_rt::WrapperFunctionBuffer` construction and content handling, including default buffers, C API conversion, copied byte ranges, C strings, and out-of-band error buffers.

## Important APIs/data structures
Uses `WrapperFunctionBuffer`, `orc_rt_WrapperFunctionBuffer`, `orc_rt_CreateWrapperFunctionBufferFromString`, `copyFrom`, `createOutOfBandError`, `empty`, `size`, `data`, and `getOutOfBandError`.

## Control flow
Each test creates a buffer through a different entry point and checks size, data equality to a test string, emptiness, and error state. The out-of-band test verifies error string retrieval rather than payload bytes.

## Dependencies
Depends on `orc-rt-c/WrapperFunction.h`, `orc-rt/WrapperFunction.h`, C string functions, and GoogleTest.

## Integration points
Wrapper buffers are the raw payload container for ORC wrapper-function calls and SPS results, including controller-disconnect and other out-of-band failures.

## Risks
C/C++ ownership conversion and string lifetime are central. Out-of-band errors must remain distinguishable from ordinary payload buffers.

## Test/build signals
Passing confirms buffer constructors preserve data and error metadata across C and C++ API boundaries.

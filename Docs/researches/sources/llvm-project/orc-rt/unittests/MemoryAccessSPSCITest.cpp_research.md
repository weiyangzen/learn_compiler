# Research: sources/llvm-project/orc-rt/unittests/MemoryAccessSPSCITest.cpp

## Purpose
Tests SPS memory-access wrapper registration and direct in-process read/write behavior.

## Important APIs and Data Structures
Uses `MemoryAccessSPSCI`, `SPSWrapperFunction`, `SimpleSymbolTable`, `DirectCaller`, fixture `MemoryAccessSPSCITest`, typed arrays, buffers, strings, and pointer values.

## Control Flow
The fixture registers memory-access symbols, resolves wrapper functions, calls them through `DirectCaller`, and verifies writes mutate local variables/buffers while reads return expected serialized values.

## Dependencies
Depends on memory-access SPSCI headers, wrapper-function serialization, symbol tables, direct caller helper, and GoogleTest.

## Integration Points
Validates the remote memory inspection/mutation wrappers without needing a full session transport.

## Risks
Risks include raw pointer misuse, vector length mismatch, endian/type-size drift, and string/buffer reads crossing invalid memory.

## Test and Build Signals
Signals are passing registration plus read/write tests for integers, pointers, buffers, and strings.

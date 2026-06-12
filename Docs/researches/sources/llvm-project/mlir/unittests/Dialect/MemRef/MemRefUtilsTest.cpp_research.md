# Research: sources/llvm-project/mlir/unittests/Dialect/MemRef/MemRefUtilsTest.cpp

## Purpose
This file covers edge cases in MemRef utility helpers.

## Important APIs/Data Structures
The tested APIs are `memref::isStaticShapeAndContiguousRowMajor` and `memref::computeSuffixProductIRBlock`. It uses `MemRefType`, `MLIRContext`, and `OpBuilder`.

## Control Flow
The first test verifies rank-0 memrefs return true for static contiguous row-major without needing stride analysis. The second test passes an empty size list to suffix-product IR generation and requires an empty result.

## Dependencies
The file depends on `mlir/Dialect/MemRef/Utils/MemRefUtils.h`, builtin types, builders, and GoogleTest.

## Integration Points
These helpers are used by MemRef transformations and lowering logic that reason about contiguous memory layouts and generated stride products.

## Risks
Both tests guard boundary conditions: rank-zero shape handling and reverse-loop underflow on empty input.

## Test/Build Signals
Passing tests indicate these utility functions handle scalar and empty-list cases without crashes or incorrect results.

# Research: sources/llvm-project/mlir/include/mlir/Dialect/Bufferization/IR/BufferizationTypeInterfaces.h

## Purpose
Provides the public C++ include for Bufferization type interfaces.

## Important APIs/Data Structures
Forward-declares `BufferizationOptions` and `BufferLikeType`, and includes generated declarations from `BufferizationTypeInterfaces.h.inc`.

## Control Flow
Tensor-like and buffer-like types implement generated interfaces so bufferization can convert non-builtin tensor abstractions to buffer types.

## Dependencies
It depends on MLIR support headers and generated interface code from `BufferizationTypeInterfaces.td`.

## Integration Points
Used by `BufferizableOpInterface.h` and any dialect defining custom tensor-like or buffer-like types.

## Risks
Type interface implementations must agree with operation bufferization; inconsistent type conversion causes verifier failures or invalid boundary ops.

## Test/Build Signals
Generated interface compilation and tests involving custom tensor-like/buffer-like types validate it.

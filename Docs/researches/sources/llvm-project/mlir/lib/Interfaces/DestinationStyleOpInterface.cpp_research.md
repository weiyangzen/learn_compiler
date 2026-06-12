# Research: sources/llvm-project/mlir/lib/Interfaces/DestinationStyleOpInterface.cpp

## Purpose
This file implements verification for destination-passing-style operations. It enforces the relationship between init operands, tensor results, and tied results.

## Important APIs/data structures
`detail::verifyDestinationStyleOpInterface` operates on `DestinationStyleOpInterface`. It uses `getDpsInitsMutable`, `getTiedOpResult`, `TensorType`, and `BaseMemRefType`. A local helper counts tensor-typed op results.

## Control Flow
The verifier scans DPS init operands. Tensor init operands are collected; memref init operands are accepted; other types are rejected. It then checks that the number of tensor results equals the number of tensor output operands and that each tied result type exactly matches its corresponding tensor operand type.

## Dependencies
It depends on `DestinationStyleOpInterface.h`, core type classes, and generated `DestinationStyleOpInterface.cpp.inc`.

## Integration Points
Structured ops and bufferization-related dialects use this interface to model destination operands and tensor result ties. The verifier protects assumptions used by transformations that rewrite tensor results through init operands.

## Risks
The check assumes `getTiedOpResult` returns a valid tied result for every tensor output operand. Type equality is exact, so dialects needing compatible-but-not-identical types must not rely on this default verifier unchanged.

## Test/build signals
Signals include verifier tests for invalid DPS operands, mismatched tensor result counts, and tied type mismatches, plus build of `MLIRDestinationStyleOpInterface`.

# Research: sources/llvm-project/mlir/include/mlir/Dialect/Bufferization/IR/BufferizableOpInterface.td

## Purpose
Defines the TableGen interface for operations that can be converted from tensor semantics to buffer semantics.

## Important APIs/Data Structures
`BufferizableOpInterface` declares methods for aliasing operands/results, memory read/write behavior, buffer type inference, in-place eligibility, region semantics, and actual bufferization.

## Control Flow
ODS emits a C++ interface. The bufferization driver queries each op through the interface during analysis and then invokes bufferization hooks to rewrite IR.

## Dependencies
It includes `mlir/IR/OpBase.td` and relies on C++ support types from `BufferizableOpInterface.h`.

## Integration Points
Implemented directly by Bufferization ops and through external models for other dialects such as tensor, func, linalg, and control-flow dialects.

## Risks
Default interface implementations are conservative; custom implementations must be precise about aliasing and writes. Contract changes affect many dialect external models.

## Test/Build Signals
Generated interface code, compilation of external models, and one-shot bufferization tests over multiple dialects validate it.

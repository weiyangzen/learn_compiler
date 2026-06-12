# Research: sources/llvm-project/mlir/include/mlir/Dialect/Bufferization/IR/BufferizationTypeInterfaces.td

## Purpose
Defines interfaces for types that participate in Bufferization type conversion.

## Important APIs/Data Structures
`Bufferization_TensorLikeTypeInterface` and `Bufferization_BufferLikeTypeInterface` declare methods for mapping tensor-like types to buffer-like types and checking compatibility.

## Control Flow
TableGen emits type interface classes. Bufferization queries tensor-like values to infer their buffer types and verifies tensor/buffer type pairs at boundaries.

## Dependencies
It includes MLIR operation/type base definitions.

## Integration Points
The generated interfaces are included by Bufferization headers and implemented by builtin or dialect-specific types that want to participate in bufferization.

## Risks
The interface extends bufferization beyond builtin tensors/memrefs; incorrect custom type implementations can undermine all downstream alias and conversion logic.

## Test/Build Signals
Generated interface files, type conversion tests, and verifier tests for boundary ops using custom type interfaces validate it.

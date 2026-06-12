# Research: sources/llvm-project/mlir/lib/Dialect/Tosa/IR/ShardingInterfaceImpl.cpp

## Purpose
This file registers external sharding interface models for selected TOSA operations. Most elementwise ops reuse generic elementwise sharding, while `tosa.matmul` and `tosa.negate` receive custom models.

## Important APIs/data structures
- `registerShardingInterfaceExternalModels(DialectRegistry &)` is the public registration hook.
- `MatMulOpSharding` implements iterator types, reduction kinds, and indexing maps for `tosa.matmul`.
- `NegateOpSharding` implements loop iterator types, indexing maps, and trivial partitioning for `tosa.negate`.
- `registerElemwiseAll` attaches `ElementwiseShardingInterface` to a variadic list of TOSA elementwise ops.
- Uses `ShardingInterface`, `ReductionKind`, `utils::IteratorType`, `AffineMap`, and shard partitioning helpers.

## Control Flow
Registration adds an extension on `TosaDialect`. It attaches generic elementwise sharding models to many unary, binary, comparison, and select-like operations. `MatMulOpSharding` reports one reduction loop after result-rank parallel loops, a sum reduction kind, and indexing maps for lhs, rhs, zero-point operands, and result. `NegateOpSharding` reports identity parallel loops for the tensor input/result, scalar maps for zero-point operands, and partitions by calling `partitionTriviallyShardableOperation`.

## Dependencies
The file depends on TOSA IR, Shard dialect operations, sharding interfaces and implementations, Affine maps, and dialect registry support. It uses ranked tensor result/input types to determine loop rank and map shapes.

## Integration Points
Clients that want TOSA sharding behavior must call `registerShardingInterfaceExternalModels` or link the sharding implementation library and register its extension. Generic sharding passes then query `ShardingInterface` on TOSA ops without those ops owning the interface in their definitions.

## Risks
`MatMulOpSharding` currently constructs fixed four-dimensional indexing maps, so it assumes the TOSA matmul rank convention used by this implementation. Unranked tensors return empty iterator/map lists and may be skipped by sharding. Missing an elementwise op in the registration list prevents generic elementwise sharding for that op.

## Test/build signals
Tests should verify interface attachment, matmul loop iterator/reduction maps, negate identity maps and partitioning, and elementwise model availability for registered ops. Build coverage comes from the `MLIRTosaShardingInterfaceImpl` target and its shard/TOSA dependencies.

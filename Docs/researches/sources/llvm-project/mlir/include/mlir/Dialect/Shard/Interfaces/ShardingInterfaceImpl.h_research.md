# Research: sources/llvm-project/mlir/include/mlir/Dialect/Shard/Interfaces/ShardingInterfaceImpl.h

## Purpose
Provides helper algorithms and reusable external model templates for implementing `ShardingInterface` on existing operations.

## Important APIs/data structures
- `getGridAxisAssignmentForLoopIterators` maps loop iterators to grid axes from operand/result shardings and affine indexing maps.
- `isAtLeastOneReductionIteratorSharded` and `getReductionGridAxes` inspect reduction-loop sharding.
- `partitionTriviallyShardableOperation` clones an op with sharded ranked tensor operands/results.
- `IndependentParallelIteratorDomainShardingInterface<Op>` models ops whose ranked tensor dimensions are independent parallel iterators.
- `ElementwiseShardingInterface<ElemwiseOp>` models elementwise operations with identity indexing maps.

## Control flow
External model implementations compute loop metadata and then either use trivial partition cloning or provide specialized behavior. Elementwise operations derive loop count from operand rank and create identity affine maps for operands and results.

## Dependencies
Depends on Shard ops, `ShardingInterface.h`, affine maps, values, IR mapping, and symbol table collection.

## Integration points
Used by dialects registering external sharding models, especially elementwise and trivially shardable operations. It supports both propagation and partition passes.

## Risks
The interface assumes projected permutation indexing maps for grid-axis assignment. The independent-parallel template has a TODO for indexing maps, so consumers must avoid relying on it where maps are required.

## Test/build signals
Tests should cover elementwise model loop/indexing maps, reduction-axis detection, trivial partition cloning, and failure behavior on non-ranked tensors or unsupported indexing maps.

# Research: sources/llvm-project/mlir/include/mlir/Dialect/Shard/Interfaces/ShardingInterface.td

## Purpose
Defines the `ShardingInterface` operation interface that lets arbitrary operations expose loop/indexing information, infer sharding, add annotations, and lower themselves into SPMD form.

## Important APIs/data structures
- `getLoopIteratorTypes` returns parallel/reduction iterator kinds.
- `getReductionLoopIteratorKinds` returns reduction semantics for reduction iterators.
- `getIndexingMaps` returns affine maps from iteration space to tensor indices.
- `getShardingOption` infers an operation-level sharding option from operand/result shardings.
- `getShardingAnnotations` derives required operand/result shardings from a selected option.
- `addShardingAnnotations` inserts missing `shard.shard` ops.
- `partition` converts the operation to partitioned/SPMD IR and populates an `IRMapping`.
- Extra declarations provide interface verification and debug printing.

## Control flow
Shard propagation invokes inference and annotation methods. The partition pass later provides partitioned operands, operand/result shardings, symbol tables, and a builder to `partition`, which replaces or maps the original op into sharded IR.

## Dependencies
Depends on `mlir/IR/OpBase.td` and default helper functions declared in `ShardingInterface.h`.

## Integration points
External models in `ShardingInterfaceImpl.h` implement this interface for operations from other dialects. Shard passes require direct descendant operations to implement it or be fully replicated.

## Risks
- Incorrect iterator types or indexing maps produce invalid sharding decisions.
- Default implementations assume simple behavior; custom ops with reductions or non-projected maps need precise overrides.
- `partition` is allowed to leave the builder at the final insertion point, so callers must not assume restoration.

## Test/build signals
Interface verifier tests should check iterator/indexing-map consistency. Propagation and partition tests should exercise default and custom implementations, reductions, and failure cases.

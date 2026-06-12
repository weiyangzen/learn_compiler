# Research: sources/llvm-project/mlir/include/mlir/Dialect/Shard/Interfaces/ShardingInterface.h

## Purpose
Public C++ header for the Shard operation interface and shared helper types used by sharding propagation and partitioning.

## Important APIs/data structures
- `ShardingArray` and `ShardingArrayRef` model loop-to-grid-axis assignments.
- `ShardingOption` stores an inferred loop sharding array, grid symbol, and an `empty` state indicating no inference yet.
- `getSharding(OpResult)` and `getSharding(OpOperand &)` retrieve attached `Sharding` plus user-annotation information.
- `detail::defaultGetShardingOption`, `defaultGetShardingAnnotations`, and `defaultAddShardingAnnotations` back default interface methods.
- `partitionFullyReplicatedOperation` implements default partitioning for fully replicated ranked tensors.
- Includes generated `ShardingInterface.h.inc`.

## Control flow
Propagation code queries annotations from operands/results, asks operations implementing `ShardingInterface` for a `ShardingOption`, then uses annotations/addition methods to make IR fully annotated. Partitioning calls interface `partition` methods or falls back to full replication.

## Dependencies
Depends on Shard ops, structured iterator utilities, values, LLVM support aliases, symbol table collection, and generated interface declarations.

## Integration points
Used by Shard propagation and partition passes, external interface models, and dialects that need to define how their ops shard.

## Risks
`ShardingOption::empty` is semantically different from full replication; confusing them can over- or under-annotate IR. Annotation retrieval must distinguish result annotations from `annotate_for_users` operand annotations.

## Test/build signals
Tests should cover default sharding inference, annotation retrieval for operands/results, full-replication partitioning, and generated interface method dispatch.

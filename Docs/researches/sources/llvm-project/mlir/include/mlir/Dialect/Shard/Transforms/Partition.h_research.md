# Research: sources/llvm-project/mlir/include/mlir/Dialect/Shard/Transforms/Partition.h

## Purpose
Declares resharding helpers used by Shard partitioning to convert a value from one sharding annotation to another.

## Important APIs/data structures
- `reshard(OpBuilder &, GridOp, ShardOp source, ShardOp target, TypedValue<ShapedType>)` inserts the necessary partitioned resharding operations.
- Overload taking a `SymbolTableCollection` resolves the grid from annotations.
- `reshardingRegisterDependentDialects` registers dialects needed by resharding lowering.

## Control flow
During partitioning, when a source value is already sharded but a user requires a different sharding, `reshard` compares source/target annotations and inserts collectives such as all-gather or other communication patterns.

## Dependencies
Depends on Shard ops and dialect registry declarations.

## Integration points
Used by partition pass and annotation insertion helpers that need to bridge mismatched shardings.

## Risks
Resharding correctness depends on source/target `ShardOp` consistency and grid symbol resolution. Dynamic shapes and unsupported sharding transitions need robust failure or fallback behavior in implementation.

## Test/build signals
Tests should cover sharded-to-replicated all-gather, replicated-to-sharded slicing/scatter paths, grid lookup overloads, and registration of dependent dialects.

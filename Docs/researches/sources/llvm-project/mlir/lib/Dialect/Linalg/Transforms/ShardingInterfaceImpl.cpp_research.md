# Research: sources/llvm-project/mlir/lib/Dialect/Linalg/Transforms/ShardingInterfaceImpl.cpp

## Purpose

This file attaches shard dialect `ShardingInterface` external models to Linalg structured ops. It exposes iterator types, indexing maps, reduction kinds, and partitioning behavior so Linalg ops can participate in sharding and distributed execution transformations.

## Important APIs/data structures

- `registerShardingInterfaceExternalModels` registers the external models for `linalg::GenericOp` and all generated Linalg structured ops.
- `StructuredOpShardingInterface<Op>` implements loop iterator, indexing map, reduction kind, and partition callbacks.
- `getReductionKind`, `getCombinerOp`, and `getReductionKindOfLinalgOp` classify reductions from Linalg region combiners.
- `partitionLinalgOpWithShardedReduction` handles sharded reduction dimensions.
- Helpers create destination-style init operands, neutral fill tensors, and `shard::AllReduceOp` operations.

## Control Flow

The sharding interface first reports Linalg loop iterator types and indexing maps, adding result maps that mirror destination-style init operands. During partitioning it rejects indexing maps that are not projected permutations. It computes grid-axis assignment for loop iterators from operand/result shardings. If no reduction iterator is sharded, it delegates to trivial operation partitioning.

For sharded reductions, the code locates the grid, computes reduction grid axes, adjusts the DPS init operand so only the leading process in each reduction group uses the original value, and gives other processes neutral-filled tensors. It partitions the op internally and then emits all-reduce operations for results whose shardings require combining partial reductions.

## Dependencies

The implementation depends on slice analysis, affine, arith, Linalg IR/interfaces, SCF, shard IR/interfaces/transforms, tensor IR, structured op utilities, symbol tables, IR mapping, and generated Linalg structured op lists.

## Integration Points

This file connects Linalg structured operations with the shard dialect's partitioning infrastructure. It is registered through `DialectRegistry` and loads the affine, arith, SCF, and tensor dialects needed for generated partitioning IR.

## Risks

Only projected-permutation indexing maps are supported. Multiple DPS init operands for sharded reductions are asserted unsupported. Reduction kind inference assumes a single recognizable combiner and currently treats some signedness cases generically. Neutral-element generation depends on `arith::getNeutralElement` and reduction pattern matching.

## Test/build signals

Build signals include successful compilation with shard dialect interfaces and generated Linalg op lists. Test signals should cover trivial sharding, sharded reduction axes, neutral init selection by process index, all-reduce insertion, generic fallback reduction kinds, unsupported indexing maps, and registration of generated structured ops.

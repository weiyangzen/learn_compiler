# Research: sources/llvm-project/mlir/lib/Dialect/Shard/Transforms/Partition.cpp

## Purpose
This file implements Shard dialect partitioning: it converts fully annotated unsharded IR into IR operating on per-device shard values, inserting explicit resharding when chained `shard.shard` annotations require a layout change.

## Important APIs/data structures
`ReshardingPattern` is the abstract base for pattern-based layout conversion. Implementations include `SplitLastAxisPattern`, `UnsplitLastAxesPattern`, `MoveLastSplitAxisPattern`, and `UpdateHaloPattern`. The `reshard` overloads apply these patterns to transform a sharded value from source to target `Sharding`. `UnshardedToShardedValueMap` is an `IRMapping` from original values to partitioned values.

Partition helpers include `shardedBlockArgumentTypes`, `partitionOperation` overloads, `getOperandShardings`, `getResultShardings`, `checkFullyAnnotated` for blocks and operations, `partitionBlock`, and `partitionFuncOp`.

## Control Flow
The pass runs on a function-like op. It snapshots blocks containing `shard.shard`, creates replacement blocks with sharded argument types, maps old block arguments to new ones, and walks original operations. `shard.sharding` ops are skipped, `shard.get_sharding` is cloned from the source annotation, `shard.shard` maps to an existing partitioned value or triggers resharding if it is chained, and ordinary operations are checked for complete annotations before being partitioned through `ShardingInterface::partition` or cloned as fully replicated.

After partitioning all relevant blocks, original blocks are erased and the function type is updated from the new entry arguments and return operands.

## Dependencies
The file depends on Shard transforms headers, Shard IR, ShardingInterface, Tensor, core builders/types/diagnostics/IRMapping/SymbolTable, control-flow and function interfaces, pass support, and LLVM ADTs.

## Integration Points
This is the consumer of sharding annotations produced by propagation or user-authored IR. It relies on Shard IR utilities for `shardShapedType`, `shardType`, grid lookup, and resharding operations such as collectives and tensor slice/insert operations. Interface implementations for other dialects plug into partitioning via `ShardingInterface::partition`.

## Risks
Partitioning requires fully annotated ranked tensor operands/results and enforces exact use patterns around `shard.shard`. Missing or extra uses cause verifier-style failures. Resharding currently supports a bounded set of patterns; unsupported layout transitions emit an error. Several resharding patterns assert static shapes or static halos/offsets. The pass erases original blocks after cloning, so mapping completeness is critical.

## Test/build signals
Tests should cover block argument annotation requirements, successful partitioning of fully replicated and trivially shardable ops, chained `shard.shard` resharding, unsupported resharding diagnostics, halo updates, function signature rewriting, and preservation of return-like op types. Build also depends on generated `PartitionBase` from Shard pass TableGen.

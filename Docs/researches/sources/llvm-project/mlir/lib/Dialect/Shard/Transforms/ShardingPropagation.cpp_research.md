# Research: sources/llvm-project/mlir/lib/Dialect/Shard/Transforms/ShardingPropagation.cpp

## Purpose
This pass propagates Shard dialect annotations across operations implementing `ShardingInterface`. It infers missing operand/result annotations from existing annotations, chooses a sharding option that minimizes resharding, and inserts `shard.shard` annotations.

## Important APIs/data structures
`ReshardingRquirementKind` ranks candidate sharding options by how much they disturb existing annotations. `getOrderedPossibleShardingAttrs` builds ordered combinations from required and optional shardings. `getReshardingRquirementKind` compares a candidate set against current operand/result annotations. `selectShardingOption` asks the interface for possible options and chooses the best. `visitOp` is the per-operation propagation routine.

The pass class is `ShardingPropagation`, generated from `ShardingPropagationBase`, and uses a `TraversalOrder` option to run backward, forward, backward-forward, or forward-backward propagation.

## Control Flow
For each function body, the pass returns early if the region is empty or contains no `shard.shard`. It only supports single-block functions. It optionally traverses the block in reverse, forward, and reverse again depending on the configured traversal. Each visited op skips terminators, constants without sharding interface, and Shard annotation ops. Other non-interface ops are an error. Interface ops collect required and optional shardings from operands and results, enumerate candidates, choose a sharding option, and call `addShardingAnnotations`.

## Dependencies
The file depends on Shard pass declarations, Shard dialect and ops, ShardingInterface, MLIR verifier, FunctionInterfaces, LLVM STL helpers, debug support, and raw streams.

## Integration Points
This pass usually runs before `Partition.cpp`, because partitioning expects fully annotated IR. It depends on each participating dialect operation implementing `ShardingInterface` correctly, especially default or custom `getShardingOption`, `getShardingAnnotations`, and `addShardingAnnotations`.

## Risks
The enum name contains the misspelling `Rquirement`, which is harmless but easy to propagate. The pass rejects non-interface operations in annotated blocks except constants and terminators, so mixed IR requires interface coverage or prior lowering. Only single-block functions are supported. Candidate enumeration can grow combinatorially with many optional annotations, though typical ops have few operands/results. Existing explicit annotations are favored, but resharding may still be selected if no better option exists.

## Test/build signals
Tests should cover forward/backward propagation modes, required versus optional annotation precedence, conflict resolution, non-interface diagnostics, single-block rejection, and validation that produced IR verifies after each propagation phase. Build depends on generated Shard pass declarations and ShardingInterface linkage.

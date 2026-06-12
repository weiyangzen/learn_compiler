# Research: sources/llvm-project/mlir/lib/Dialect/Shard/Interfaces/ShardingInterface.cpp

## Purpose
This file implements generated ShardingInterface hooks and default helper algorithms for inferring, adding, and consuming Shard dialect annotations. It provides common behavior for operations that can propagate sharding through affine indexing maps and partition themselves.

## Important APIs/data structures
Key public helpers include `getSharding(OpResult)`, `getSharding(OpOperand &)`, `detail::defaultGetShardingOption`, `detail::defaultGetShardingAnnotations`, `detail::defaultAddShardingAnnotations`, `partitionFullyReplicatedOperation`, `getGridAxisAssignmentForLoopIterators`, `isAtLeastOneReductionIteratorSharded`, `getReductionGridAxes`, and `partitionTriviallyShardableOperation`.

`ShardingOption` carries the chosen grid and per-loop sharding array. `checkOperandAffineExpr` accepts operand indexing expressions composed of dimension identifiers and simple constant multiplications/additions, returning loop positions used by a tensor dimension. `fillShardingOption` enforces that one grid axis is not assigned to conflicting loop iterators.

## Control Flow
Default option inference first verifies the interface implementation, then uses result shardings with projected-permutation maps to assign grid axes to loop iterators. It next scans operand shardings and infers compatible loop assignments from affine expressions. If no sharding appears, it marks the option empty. Annotation generation maps the option back to operand and result `Sharding` values and inserts `shard.shard` ops via the Shard IR helpers.

Partition helpers either clone fully replicated ops as-is or clone trivially shardable ops and rewrite result types to their sharded equivalents. Reduction helpers derive which loop iterators and grid axes participate in sharded reductions.

## Dependencies
The file depends on generated ShardingInterface implementation includes, Shard IR, Tensor dialect, affine maps/expressions, IR mapping, debug utilities, and LLVM containers.

## Integration Points
Sharding propagation calls default option inference and annotation insertion for interface ops. Partitioning calls the partition helper methods, often through virtual interface dispatch. External dialect interface implementations can reuse these defaults when their indexing maps match the expected affine restrictions.

## Risks
The default inference is intentionally limited: result maps must be projected permutations and operand affine expressions must be simple enough for `checkOperandAffineExpr`. Multiple loop indices in one operand dimension are ambiguous unless another annotation has already pinned one of them. Conflicting grids or duplicated grid axes cause failure. Non-ranked tensor and scalar handling differs from ranked tensor handling, so interface implementers must provide consistent maps and loop types.

## Test/build signals
Tests should cover default propagation through elementwise-style projected maps, conflict detection for duplicate grid axes, ambiguous operand expressions, full replication for scalars/0-D tensors, default annotation insertion, and partition cloning. Build depends on `MLIRShardingInterfaceIncGen`.

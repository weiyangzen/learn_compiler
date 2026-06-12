# Research: sources/llvm-project/mlir/include/mlir/Dialect/Shard/Transforms/Passes.td

## Purpose
Defines Shard transformation pass metadata for sharding propagation, simplification, and SPMD partitioning.

## Important APIs/data structures
- `ShardingPropagation` is an interface pass on `FunctionOpInterface` that annotates operation operands/results with `shard.shard` and stores sharding options.
- `traversal` option selects propagation order with default backward-forward.
- `ShardSimplify` applies simplification/folding patterns such as all-reduce endomorphism simplification, all-slice/all-reduce folding into reduce-scatter, and static grid-shape folding.
- `Partition` is an interface pass that converts fully annotated functions into SPMD form.

## Control flow
Pipelines generally run propagation to make sharding explicit, optionally simplify, then partition fully annotated functions into per-device IR and collectives.

## Dependencies
Depends on `PassBase.td` and Shard dialect dependent declarations. Generated code also references `mlir::shard::TraversalOrder`.

## Integration points
Coordinates with `ShardingInterface`, Shard ops, simplification patterns, and resharding utilities.

## Risks
- Partition requires all ranked tensor operands/results/block arguments to be annotated; incomplete propagation causes failure.
- Operations must implement `ShardingInterface` unless fully replicated.
- Multiple-return functions require consistent return shardings supplied by the annotation stage.

## Test/build signals
Tests should run propagation with each traversal option, verify simplification rewrites, and partition annotated examples into expected per-device tensor shapes and collective ops.

# Research: sources/llvm-project/mlir/lib/Dialect/Arith/Transforms/ShardingInterfaceImpl.cpp

## Purpose
This file attaches a Sharding interface model to `arith.constant`. It allows tensor constants to participate in shard partitioning while scalar constants remain replicated.

## Important APIs/data structures
`ConstantShardingInterface` implements `ShardingInterface::ExternalModel` for `arith::ConstantOp`. It provides loop iterator types, indexing maps, sharding options, and partitioning logic. It uses `Sharding`, `ShardingOption`, `ShardingArray`, `IRMapping`, and `SymbolTableCollection`.

## Control Flow
For ranked tensor constants, the interface reports all-parallel iterators and an identity indexing map. `getShardingOption` requires a result sharding; tensor constants mirror the result split axes and grid, while scalars return a replicated option on the same grid. Partitioning handles splat `DenseTypedElementsAttr` by computing a sharded result type, resizing the splat attribute, creating a new constant, and mapping old results and operations to new ones. Non-dense or scalar constants are cloned.

## Dependencies
Dependencies include the Shard sharding interface implementation, Arith IR, the local Arith sharding registration header, Shard interface types, and dialect registry APIs.

## Integration Points
`registerShardingInterfaceExternalModels` attaches the model through an Arith dialect extension. Shard partitioning pipelines use it when constants appear in partitioned tensor programs.

## Risks
Non-splat dense tensor constants fail partitioning. The code assumes exactly one result sharding and requires result sharding to exist for a sharding option.

## Test/build signals
Built in `MLIRArithTransforms`. Tests should cover scalar replication, ranked tensor identity maps, splat constant resizing under a grid, and failure for unsupported non-splat constants.

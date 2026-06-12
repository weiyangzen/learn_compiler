# Research: sources/llvm-project/mlir/lib/Dialect/Tensor/Extensions/ShardingExtensions.cpp

## Purpose

This file attaches sharding interface external models to tensor creator operations. It enables `tensor.empty` and `tensor.splat` to participate in sharding partitioning by describing their iterator types, indexing maps, and partitioned result construction.

## Important APIs/data structures

- `CreatorOpShardingInterface<OpTy>` is a template external model for tensor creator ops.
- `getLoopIteratorTypes` returns one parallel iterator per result rank dimension.
- `getIndexingMaps` returns identity maps for operands and results when the result is ranked.
- `partition` builds or clones the partitioned creator operation, computes shard result types, handles dynamic shard dimensions, and maps the original result to the new result.
- `registerShardingInterfaceExternalModels` attaches the model to `tensor::EmptyOp` and `tensor::SplatOp`.

## Control Flow

Registration adds a dialect extension for `TensorDialect`; when the dialect is loaded, the external model is attached to `EmptyOp` and `SplatOp`.

Partitioning first asserts a single result sharding, computes the original ranked tensor type, and derives the shard type. Rank-zero results keep the original type. For ranked non-scalar tensors, the code looks up the shard grid and calls `shardType`. If the shard type contains new dynamic dimensions, it builds sharding, process index, and shard shape operations to produce dynamic sizes, then creates a new creator op with those sizes. Otherwise it clones the original op through the partition map. The new result type is set to the shard type.

## Dependencies

The file includes tensor sharding extension headers, sharding interface and implementation headers, tensor IR, and dialect registry support. It uses `RankedTensorType`, `ShapedType`, `AffineMap`, `IRMapping`, `SymbolTableCollection`, `OpBuilder`, `GridOp`, `Sharding`, `ShardingOp`, `ProcessMultiIndexOp`, and `ShardShapeOp`.

## Integration Points

The extension integrates tensor creator ops with the shard dialect's `ShardingInterface`. It depends on sharding attributes and grid lookup to compute per-device result shapes. The `partitionMap` is the bridge back to the caller, recording replacement of the original tensor result with the sharded result.

## Risks

The dynamic-shard path asserts that the original result has one use and that old and shard ranks match. It also bails out conceptually when dynamic sharding information is absent, but the implementation primarily relies on assertions and construction assumptions. Unranked tensor results return no indexing maps. Any new tensor creator op using this model must have compatible result and dynamic-size operand conventions.

## Test/build signals

`MLIRTensorShardingExtensions` builds this file and links tensor dialect, core IR, and sharding interface libraries. Tests should verify sharding registration for `tensor.empty` and `tensor.splat`, partitioning of static shapes, dynamic original dimensions, newly dynamic shard dimensions, rank-zero tensors, and identity indexing maps.

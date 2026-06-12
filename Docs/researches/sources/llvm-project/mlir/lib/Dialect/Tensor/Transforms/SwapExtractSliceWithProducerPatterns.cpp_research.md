# Research: sources/llvm-project/mlir/lib/Dialect/Tensor/Transforms/SwapExtractSliceWithProducerPatterns.cpp

## Purpose
This file provides helper rewrites for swapping tensor slice operations with producers or consumers that implement `TilingInterface`. The transformations support tile-and-fuse workflows by replacing an extract slice with a tiled producer result, or replacing insert slices into a consumer with a tiled consumer implementation.

## Important APIs/data structures
- `replaceExtractSliceWithTiledProducer(OpBuilder &, tensor::ExtractSliceOp, OpResult)` is the producer-side helper.
- `replaceInsertSlicesWithTiledConsumer(OpBuilder &, ArrayRef<tensor::InsertSliceOp>, ArrayRef<OpOperand *>)` is the consumer-side helper.
- Uses `TilingInterface`, `TilingResult`, `OpFoldResult`, and `tensor::ExtractSliceOp`.

## Control Flow
The extract-slice helper checks that the producer owner implements `TilingInterface`, rejects non-unit strides, asks the producer to generate the requested result tile, and, if the original slice was rank-reducing, wraps the tiled value in a rank-reducing `tensor.extract_slice` to restore the original type. The insert-slice helper checks that slice and operand lists are non-empty and same-sized, verifies every operand belongs to the same tiling-capable consumer, gathers operand numbers plus slice offsets and sizes, rejects non-unit strides, and calls `getTiledImplementationFromOperandTiles`.

## Dependencies
The file depends on Tensor IR, Tensor transform declarations, static value utilities, `TilingInterface`, and LLVM debug support. It assumes tiling interface implementations only support unit-stride tile requests.

## Integration Points
These helpers are called by transformations that perform fusion around tensor slice boundaries. They are not pattern classes themselves; they provide reusable logic for passes that have already identified a producer `OpResult` or a set of consumer operands corresponding to insert slices.

## Risks
Only unit strides are supported. The rank-reducing producer path assumes a single tiled result value and creates an additional slice to match the original type. The consumer path requires all operand tiles to target one consumer operation; mismatched owners or list sizes fail early.

## Test/build signals
Tests should cover successful producer tiling, rank-reducing extract restoration, non-unit stride rejection, successful multi-operand consumer tiling, empty slice list rejection, mismatched slice/operand list rejection, and operands from different consumers. Build coverage requires operations implementing `TilingInterface`.

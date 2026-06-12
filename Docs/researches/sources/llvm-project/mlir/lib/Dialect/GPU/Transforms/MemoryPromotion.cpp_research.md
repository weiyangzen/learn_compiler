# Research: sources/llvm-project/mlir/lib/Dialect/GPU/Transforms/MemoryPromotion.cpp

## Purpose
Provides utilities to promote a GPU function memref argument into workgroup memory by adding a workgroup attribution and emitting copies into and out of that buffer.

## Important APIs/data structures
The public entry point is `mlir::promoteToWorkgroupMemory(GPUFuncOp op, unsigned arg)`. Helpers are `insertCopyLoops` and `insertCopies`, using `ImplicitLocOpBuilder`, `scf::buildLoopNest`, `memref::DimOp`, `memref::LoadOp`, `memref::StoreOp`, `gpu::ThreadIdOp`, `gpu::BlockDimOp`, and `affine::mapLoopToProcessorIds`.

## Control Flow
Promotion creates a workgroup-memory memref type with the same static shape and element type, adds it as a workgroup attribution, replaces uses of the original argument, then inserts a prologue copy from the argument to workgroup memory and an epilogue copy back. Copy loops are mapped across GPU thread dimensions in reverse innermost order.

## Dependencies
Depends on GPU, Affine loop mapping, Arith constants, MemRef, and SCF loop construction.

## Integration Points
Used by transformations that want explicit workgroup-memory staging inside `gpu.func`. The unconditional barriers inserted around the original body can later be simplified by barrier elimination.

## Risks
Requires a static-shape non-rank-zero memref argument and single-block region structure. It unconditionally copies the whole memref both ways and inserts barriers, which may be excessive for read-only, write-only, or partially used buffers.

## Test/build signals
Tests should verify address-space attribution, copy loop bounds, thread mapping, barriers, use replacement order, and assertion expectations for unsupported shapes or region structure.

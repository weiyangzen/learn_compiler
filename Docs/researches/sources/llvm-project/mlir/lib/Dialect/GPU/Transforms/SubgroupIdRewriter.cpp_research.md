# Research: sources/llvm-project/mlir/lib/Dialect/GPU/Transforms/SubgroupIdRewriter.cpp

## Purpose
Expands `gpu.subgroup_id` into arithmetic over thread IDs, block dimensions, and subgroup size for targets where subgroup ID is the linear thread ID divided by subgroup size.

## Important APIs/data structures
Defines `GpuSubgroupIdRewriter`, an `OpRewritePattern<gpu::SubgroupIdOp>`. It uses `gpu::getKnownDimensionSizeAround`, `gpu::ThreadIdOp`, `gpu::BlockDimOp`, `gpu::SubgroupSizeOp`, `arith::MulIOp`, `arith::AddIOp`, and `arith::DivUIOp`.

## Control Flow
The rewrite tries to materialize known block dimensions as constants. It creates thread IDs for x/y/z, computes `tid.x + dim.x * (tid.y + dim.y * tid.z)` with no-signed/unsigned-wrap flags, divides by `gpu.subgroup_size`, and replaces the original op.

## Dependencies
Depends on Arith, GPU dialect utilities, Index dialect includes, builders, and rewrite infrastructure.

## Integration Points
Registered through `populateGpuSubgroupIdPatterns` for GPU lowering pipelines that need to remove abstract subgroup ID operations.

## Risks
The formula assumes x is the fastest-varying thread dimension. Overflow flags rely on the documented hardware-size assumptions. Unknown dimensions fall back to dynamic `gpu.block_dim` operations.

## Test/build signals
Tests should cover known and unknown block dimensions, all arithmetic operands, no-wrap flags, subgroup-size op creation, and replacement of the original result.

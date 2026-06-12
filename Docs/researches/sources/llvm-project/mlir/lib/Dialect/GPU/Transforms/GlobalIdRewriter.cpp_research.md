# Research: sources/llvm-project/mlir/lib/Dialect/GPU/Transforms/GlobalIdRewriter.cpp

## Purpose
Provides an in-dialect rewrite for `gpu.global_id`, expanding it into block, block-dimension, and thread identifiers for targets where the global ID is computed as `threadId + blockId * blockDim`.

## Important APIs/data structures
The main pattern is `GpuGlobalIdRewriter`, an `OpRewritePattern<gpu::GlobalIdOp>`. It emits `gpu::BlockIdOp`, `gpu::BlockDimOp`, `gpu::ThreadIdOp`, `arith::MulIOp`, and `arith::AddIOp`.

## Control Flow
On a `gpu::GlobalIdOp`, the pattern reads the dimension, creates `blockId` and `blockDim`, multiplies them, creates `threadId`, and replaces the original op with the integer addition result.

## Dependencies
Depends on GPU dialect operations, Arith integer operations, pattern rewriting, and the generated GPU transform pass declarations.

## Integration Points
Exposed through `mlir::populateGpuGlobalIdPatterns`, so pass pipelines can add the rewrite to a `RewritePatternSet` before target-specific lowering.

## Risks
The rewrite assumes the target's global ID semantics match the documented formula and preserves only index-typed arithmetic. It should not be used for targets with different launch indexing semantics.

## Test/build signals
Tests should verify all dimensions, type preservation to index, and interaction with canonicalization. Build failures would usually surface as missing GPU or Arith dialect link dependencies.

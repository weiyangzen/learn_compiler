# Research: sources/llvm-project/mlir/lib/Dialect/Affine/Transforms/PipelineDataTransfer.cpp

## Purpose
This file implements a pass that pipelines explicit affine DMA data transfers across loop iterations. It double-buffers data and tag memrefs, then skews loop-body operations so DMA starts for one iteration overlap with computation and waits for adjacent iterations.

## Important APIs/data structures
`PipelineDataTransfer` derives from `AffinePipelineDataTransferBase` and stores a vector of `AffineForOp`s to process post-order. Key helpers are `getTagMemRefPos`, `doubleBuffer`, `checkTagMatch`, `findMatchingStartFinishInsts`, and `runOnAffineForOp`. The implementation uses `AffineDmaStartOp`, `AffineDmaWaitOp`, `AffineApplyOp`, `memref::AllocOp`, `memref::DeallocOp`, `replaceAllMemRefUsesWith`, `createAffineComputationSlice`, `getReachableAffineApplyOps`, `isOpwiseShiftValid`, and `affineForOpBodySkew`.

## Control Flow
`runOnOperation` gathers affine loops and processes them in collected walk order so inner loops are handled before outer rewrites invalidate them. `runOnAffineForOp` requires a constant trip count and matching DMA start/wait pairs. `findMatchingStartFinishInsts` selects incoming DMA starts to faster memory, filters conflicts with outgoing DMAs, ensures faster-memory buffers do not escape the loop, and pairs starts with waits that use the same tag memref and indices. For each pair, `doubleBuffer` allocates a new memref with leading dimension two, rewrites dominated uses with `iv / step % 2`, and inserts a dealloc after the loop; the same is done for tag memrefs. The pass then recomputes DMA pairs, assigns shift zero to DMA starts and their affine operand computation slices and shift one to other body ops, validates shifts, and calls `affineForOpBodySkew`.

## Dependencies
The pass depends on affine analysis, loop analysis, affine loop utilities, affine IR DMA ops, affine utils, func ops, memref dialect, builders, dominance, dense maps, and LLVM debug support.

## Integration Points
`createPipelineDataTransferPass` exposes the pass for `func::FuncOp`. It pairs naturally with affine data copy/DMA generation, because it expects explicit affine DMA start/wait operations and tag memrefs.

## Risks
The pass currently handles incoming DMA pipelining only and conservatively avoids outgoing DMA conflicts. It requires constant loop trip counts and non-escaping faster-memory buffers. `doubleBuffer` assumes a leading double-buffering dimension and may fail for non-dereferencing uses. Tag matching only compares the same SSA tag indices and does not perform full memory last-write/data-flow analysis. If shift validation or body skewing fails, IR remains valid but unpipelined.

## Test/build signals
Tests should cover constant-trip DMA loops, unknown trip count no-op, unmatched tags, escaping faster-memory buffers, outgoing DMA conflicts, double-buffered data and tag memrefs, cleanup of dead old alloc/deallocs, generated `iv mod 2` indexing, and body skew validation. Build coverage requires affine DMA ops, memref, and affine loop utilities.

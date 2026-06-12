# Research: sources/llvm-project/mlir/lib/Dialect/Affine/Transforms/AffineDataCopyGeneration.cpp

## Purpose
This file implements the affine data copy generation pass. The pass promotes accessed regions of slow-memory memrefs into explicitly managed fast-memory buffers, inserting copy-in/copy-out operations or DMA operations and rewriting affine loads/stores to use the promoted buffers.

## Important APIs/data structures
`AffineDataCopyGeneration` derives from the generated `AffineDataCopyGenerationBase`. It stores pass options for slow, fast, and tag memory spaces, DMA generation, minimum DMA transfer size, non-unit-stride behavior, and fast-memory capacity. It uses `AffineCopyOptions`, `affineDataCopyGenerate`, `getMemoryFootprintBytes`, `promoteIfSingleIteration`, and affine load/store canonicalization patterns. `copyNests` is a `DenseSet<Operation *>` tracking generated copy loops so traversal does not recursively copy inside newly emitted copy code.

## Control Flow
`runOnOperation` creates a reusable zero index, initializes `copyNests`, and runs `runOnBlock` for each function block. `runOnBlock` partitions a block into ranges: straight-line affine memory-access ranges and individual `affine.for` ranges. For each loop, it first copies the preceding range, then decides whether to recurse into the loop body or copy the whole loop based on fast-memory footprint and the `skipNonUnitStrideLoops` option. Final ranges are copied after traversal. After copy generation, the pass walks generated copy nests, promotes single-iteration affine loops, gathers affine loads/stores, and greedily canonicalizes those operations.

## Dependencies
The pass depends on affine analysis utilities for memory footprints, affine loop utilities for promotion and copy generation, affine IR, arith constants, func and memref dialects, and the greedy rewrite driver. Pass declarations come from `Passes.h.inc`.

## Integration Points
Factory functions `createAffineDataCopyGenerationPass(...)` and `createAffineDataCopyGenerationPass()` expose configured and default pass construction. The pass is intended to run on `func::FuncOp` and is usually meaningful after tiling or other locality transformations because it copies region footprints around loop nests.

## Risks
The file explicitly notes that strided stores are not correctly handled. Footprint computation can be unknown, in which case the pass assumes a loop fits in fast memory. Straight-line code is also assumed not to exhaust capacity, so the pass may rely on downstream diagnostics from copy generation. DMA correctness depends on memory-space options and tag-space configuration.

## Test/build signals
Tests should check generated copy nests, DMA and non-DMA modes, capacity-driven recursion, non-unit-stride skipping, single-iteration loop promotion, and canonicalized affine load/store indices. Build coverage requires affine analysis, loop utilities, arith, func, memref, and greedy rewrite dependencies.

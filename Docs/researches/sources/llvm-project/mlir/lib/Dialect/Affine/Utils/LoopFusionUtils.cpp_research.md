# Research: sources/llvm-project/mlir/lib/Dialect/Affine/Utils/LoopFusionUtils.cpp

## Purpose

This file implements Affine dialect loop fusion support utilities. It decides whether two affine loop nests can be fused, computes and applies producer-consumer or sibling computation slices, promotes trivial slice loops, estimates fusion compute cost, and identifies producer-consumer memrefs.

The code is utility-oriented rather than a standalone pass. It is used by affine loop fusion transformations that need legality checks, slice construction, insertion-point selection, and cost modeling.

## Important APIs/data structures

Public functions implemented here include:

- `mlir::affine::canFuseLoops(AffineForOp srcForOp, AffineForOp dstForOp, unsigned dstLoopDepth, ComputationSliceState *srcSlice, FusionStrategy fusionStrategy)`: checks fusion legality and computes a source slice.
- `mlir::affine::fuseLoops(AffineForOp srcForOp, AffineForOp dstForOp, const ComputationSliceState &srcSlice, bool isInnermostSiblingInsertion)`: clones the source loop nest into the destination insertion point and applies slice bounds.
- `mlir::affine::getLoopNestStats(AffineForOp forOpRoot, LoopNestStats *stats)`: collects per-loop child relationships, constant trip counts, and operation counts.
- `mlir::affine::getComputeCost(AffineForOp forOp, LoopNestStats &stats)`: computes a simple dynamic operation-count cost.
- `mlir::affine::getFusionComputeCost(...)`: estimates the operation-count cost after fusing a source slice into a destination loop nest.
- `mlir::affine::gatherProducerConsumerMemrefs(...)`: computes memrefs written by source operations and read by destination operations.

Important local helpers include:

- `getLoadAndStoreMemRefAccesses()`: maps memrefs touched by a loop nest and records whether any touch is a store.
- `getFirstDependentOpInRange()` and `getLastDependentOpInRange()`: locate block-level operations between two loops that constrain fused-loop insertion.
- `getFusedLoopNestInsertionPoint()`: computes a legal insertion point range for the fused nest.
- `gatherLoadsAndStores()`: collects affine memory accesses and rejects nests containing `affine.if`.
- `getMaxLoopDepth()`: finds the deepest destination loop level allowed by dependence checks.
- `promoteSingleIterReductionLoop()`: special handling for single-iteration reduction loops in sibling fusion.

The major data structures are `ComputationSliceState`, `FusionStrategy`, `FusionResult`, and `LoopNestStats`, all consumed from affine analysis/utility headers.

## Control Flow

`canFuseLoops()` is the main legality path. It first rejects depth zero and loops in different blocks. It then asks `getFusedLoopNestInsertionPoint()` whether the fused loop can be inserted without violating dependencies with intervening operations.

The function gathers affine loads and stores from both loop nests. If either nest contains `affine.if`, it rejects fusion because the utility does not model conditional accesses here.

For producer-consumer fusion, it calls `getMaxLoopDepth()` to ensure fusing at the requested destination depth does not violate intra-destination dependences. That helper filters destination accesses to producer-consumer memrefs, computes the innermost common loop depth, and uses `checkMemrefAccessDependence()` across access pairs to find a safe depth.

Next, `canFuseLoops()` filters source memory operations according to the fusion strategy:

- Generic fusion considers all memory operations.
- Producer-consumer fusion considers source stores.
- Sibling fusion considers source loads from the strategy's sibling-fusion memref.

It then calls `computeSliceUnion()` to compute the slice inserted into the destination. Slice failures are translated to `FusionResult` values.

`fuseLoops()` applies a successful slice. It clones the source loop nest at `srcSlice.insertPoint`, maps original IVs to cloned IVs, rewrites cloned loop bounds from `srcSlice.lbs` and `srcSlice.ubs`, and then promotes single-iteration slice loops. If the slice is a unit slice and sibling insertion occurs at the innermost level, reduction loops use `promoteSingleIterReductionLoop()` to absorb iter args into the parent loop and move forward-slice users after the new loop.

Cost utilities first collect `LoopNestStats`, then recursively multiply per-iteration operation counts by trip counts. `getFusionComputeCost()` adjusts trip counts for the slice and models store-to-load forwarding when the source slice has a single iteration.

## Dependencies

This file depends on:

- Affine analysis: dependence checking, memref access modeling, loop analysis, computation slice computation, producer-consumer access helpers.
- Affine IR interfaces: `AffineReadOpInterface`, `AffineWriteOpInterface`, `AffineForOp`, and `AffineIfOp`.
- Affine loop utilities: single-iteration promotion and slice trip-count helpers.
- Slice and topological sort analysis: forward slices and movement of dependent operations.
- `IRMapping`, `OpBuilder`, and `IRRewriter`: cloning and loop replacement.
- LLVM debug/logging utilities.

## Integration Points

The utilities are designed for affine loop-fusion passes. The pass can call `canFuseLoops()` for candidate loop pairs, use the returned `ComputationSliceState`, estimate profitability with `getFusionComputeCost()`, and finally call `fuseLoops()`.

The code integrates with `LoopUtils.cpp` through `promoteIfSingleIteration()` and with affine dependence analysis through `MemRefAccess`, `DependenceResult`, and slice computation. It also exposes `gatherProducerConsumerMemrefs()` for other analyses that need to reason about source writes consumed by destination reads.

## Risks

Dependence screening for intervening operations uses memref identity and store/load presence as a conservative block-level filter, not a full dependence polyhedron for every intervening operation. It is used to choose insertion points but can be conservative or miss non-affine effects.

`affine.if` inside candidate loop nests is unsupported and causes precondition failure. This limits fusion for conditionally executed affine accesses.

Producer-consumer max-depth logic is explicitly not generalized for forward slice fusion and is guarded by an assertion that the source precedes the destination for that strategy.

The compute cost model is a simple operation-instance count. It does not model memory bandwidth, cache locality, vectorization, operation latency, or target-specific costs. Store-load forwarding is modeled only for single-iteration slices and only by subtracting simple load/store counts.

Single-iteration reduction promotion rewrites parent loop yields and may move forward-slice users for sibling fusion. Incorrect assumptions about reduction shape or user placement would affect SSA dominance and result ordering.

The stats collector supports only constant trip-count loop nests. Non-constant trip counts interrupt stats collection and make cost queries unavailable.

## Test/build signals

Build signals come from compiling the `MLIRAffineUtils` library with affine analysis and transform utilities linked.

Useful behavioral tests include:

- Fusion rejection for loops in different blocks, depth zero, invalid insertion points, and nests containing `affine.if`.
- Producer-consumer fusion at legal and illegal destination depths.
- Sibling fusion using a specific memref.
- Correct cloning and bound rewriting from `ComputationSliceState`.
- Promotion of single-iteration slice loops and reduction slice loops.
- Cost-model tests with constant trip counts and single-iteration slice store-load forwarding.

Debug output uses `DEBUG_TYPE "affine-fusion-utils"`, so `-debug-only=affine-fusion-utils` is a useful diagnostic signal when fusion decisions are unexpected.

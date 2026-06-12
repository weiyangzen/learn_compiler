# Research: sources/llvm-project/mlir/lib/Dialect/SCF/Utils/Utils.cpp

## Purpose

`Utils.cpp` implements miscellaneous SCF loop transformation utilities. It covers outlining regions, loop unrolling and unroll-jam, loop normalization, loop coalescing/collapse, tiling, fusion of independent sibling loops, forall normalization, perfect-nest checks, constant trip-count extraction, and parallel-loop unrolling.

## Important APIs/data structures

- Yield and outlining helpers: `replaceLoopNestWithNewYields()`, `outlineSingleBlockRegion()`, and `outlineIfOp()`.
- Loop discovery and shape helpers: `getInnermostParallelLoops()`, `getPerfectlyNestedLoops()`, `isPerfectlyNestedForLoops()`, `getConstLoopBounds()`, and `getConstLoopTripCounts()`.
- Unrolling helpers: `generateUnrolledLoop()`, `loopUnrollByFactor()`, `loopUnrollFull()`, `loopUnrollJamByFactor()`, and `parallelLoopUnrollByFactors()`.
- Normalization and coalescing helpers: `emitNormalizedLoopBounds()`, `denormalizeInductionVariable()`, `coalesceLoops()`, `coalescePerfectlyNestedSCFForLoops()`, and `collapseParallelLoops()`.
- Tiling/fusion helpers: `tile()`, `tilePerfectlyNested()`, `extractFixedOuterLoops()`, `fuseIndependentSiblingForallLoops()`, `fuseIndependentSiblingForLoops()`, and `normalizeForallOp()`.
- Core data structures include `scf::ForOp`, `scf::ParallelOp`, `scf::ForallOp`, `LoopLikeOpInterface`, `Range`, `TileLoops`, `Loops`, `IRMapping`, `SetVector<Value>`, and `UnrolledLoopInfo`.

## Control Flow

Most transformations follow a normalize-transform-denormalize pattern. Loop coalescing first rewrites each loop to zero lower bound and unit step, preserves original IV semantics by inserting denormalization code, creates a linearized upper bound as the product of normalized trip counts, and then delinearizes the new IV inside the fused body.

Unrolling computes static or dynamic trip counts, optionally creates an epilogue loop for leftover iterations, scales the main loop step, clones the original body with IV and iter-arg remapping, and updates yields. Unroll-jam is stricter: it requires invariant inner bounds, no results on the outer loop, and a static trip count divisible by the jam factor before duplicating loop-carried values and cloning sub-blocks into inner loops.

Outlining captures region values defined above, creates a `func.func`, moves the original single block into the function body, emits a call in a reconstructed block, and replaces captured uses inside the outlined function. Tiling strip-mines loops by scaling steps and sinking new inner loops under targets. Sibling fusion builds a new loop after the source, clones target and source bodies under shared mappings, and replaces both old loops with slices of the fused results.

## Dependencies

The file depends on SCF, affine, arith, func, IR mapping, pattern rewriting, slice analysis, side-effect interfaces, region utilities, LLVM APInt, debug logging, and small-vector helpers. It relies heavily on `RewriterBase`, `IRRewriter`, `OpBuilder`, `arith` integer operations, and affine utilities for index expressions.

## Integration Points

These utilities back MLIR transform passes and pattern rewrites that operate on SCF loops. They integrate with `scf::ForOp::replaceWithAdditionalYields()`, `promoteIfSingleIteration()`, `LoopLikeOpInterface`, `func::FuncOp`, `affine::AffineDelinearizeIndexOp`, and region utilities such as `replaceAllUsesInRegionWith()` and `getUsedValuesDefinedAbove()`.

## Risks

Many helpers assume structurally valid loop nests, positive steps, invariant inner bounds, or single-block regions. Dynamic integer loop math uses signed or unsigned arithmetic in specific places, and comments call out signedness limitations for trip-count extraction. Transformations that splice bodies or clone operations must preserve iter-arg/yield contracts; otherwise they can create invalid SSA or mismatched loop result types.

## Test/build signals

Build signal is successful compilation of `MLIRSCFUtils`. Behavioral tests should cover static and dynamic unrolling, epilogue generation, unroll-jam rejection paths, coalescing of nested loops with iter_args, parallel loop collapse/unroll, outlining of `scf.if` regions, forall normalization, and verifier-clean IR after tiling and fusion.

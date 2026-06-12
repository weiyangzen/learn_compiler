# Research: sources/llvm-project/mlir/include/mlir/Dialect/SCF/Utils/Utils.h

## Purpose
Declares general SCF utility functions for loop construction, outlining, coalescing, collapsing, unrolling, tiling, normalization, and parallel loop manipulation.

## Important APIs/Data Structures
Important APIs include `replaceLoopNestWithNewYields`, `outlineSingleBlockRegion`, `outlineIfOp`, `extractForInductionVarCmp`, `coalesceLoops`, `collapseParallelLoops`, `loopUnrollByFactor`, `loopUnrollFull`, `loopUnrollJamByFactor`, `denormalizeInductionVariable`, `tile`, `getPerfectlyNestedLoops`, `normalizeForallOp`, `generateUnrolledLoop`, and `parallelLoopUnrollByFactors`. Types include `UnrolledLoopInfo`, `Loops`, and `TileLoops`.

## Control Flow
Utilities rewrite loop nests, move regions to functions, combine or split iteration spaces, clone/unroll bodies with operand remapping, normalize forall bounds, and create tiled outer/inner loop structures.

## Dependencies
Depends on SCF IR, pattern matching, MLIR support aliases, LLVM STL extras, optional, and tuple. Forward declares function ops/calls and core IR builders/regions.

## Integration Points
Used by SCF transformation passes and transform dialect operations for lower-level loop rewrites.

## Risks
Loop rewrites must preserve yielded values, dominance, induction-variable semantics, and result replacement order. Outlining must capture external values correctly. Coalescing/collapsing require exact mapping from original to new induction variables.

## Test/Build Signals
Tests should exercise perfect and imperfect nests, yielded loop-carried values, function outlining, full/partial unrolls, unroll-and-jam, forall normalization, and parallel loop collapse/unroll mappings.

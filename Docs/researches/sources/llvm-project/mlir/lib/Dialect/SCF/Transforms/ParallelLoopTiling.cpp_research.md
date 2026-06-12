# Research: sources/llvm-project/mlir/lib/Dialect/SCF/Transforms/ParallelLoopTiling.cpp

## Purpose
This file tiles innermost `scf.parallel` loops by creating an outer parallel loop over tiles and an inner parallel loop over points within each tile. It supports either min-bounded inner loops or fixed inner bounds guarded by an in-bounds `scf.if`.

## Important APIs/data structures
- `mlir::scf::tileParallelLoop(ParallelOp, ArrayRef<int64_t>, bool)` returns the generated outer and inner `scf.parallel` operations.
- `ParallelLoopTiling` is the pass implementation generated from `SCFParallelLoopTilingBase`.
- `getInnermostParallelLoops` from SCF utils selects candidate loops.
- The pass options include tile sizes and `noMinMaxBounds`.

## Control Flow
The public helper materializes tile-size constants, multiplies original steps by tile sizes for the outer loop, and computes inner bounds. If static bounds show the trip count is divisible by the tile size, the inner bound is the outer step. Otherwise the normal mode uses `affine.min(step * tileSize, ub - outerIv)`. In `noMinMaxBounds` mode it uses the full outer step as the inner bound and emits an in-bounds predicate around the moved original body. The original body is moved into the inner loop or into the guarded then region, original induction variable uses are replaced by `outerIv + innerIv`, and the original op is erased. The pass validates that no tile size is zero and tiles innermost parallel loops without reductions.

## Dependencies
The file depends on generated SCF pass declarations, affine ops for dynamic min bounds, arith ops for index arithmetic and predicates, SCF IR, SCF transform declarations, and SCF utilities.

## Integration Points
The pass factory `createParallelLoopTilingPass(ArrayRef<int64_t>, bool)` exposes parameterized tiling. The transform is useful before mapping or lowering parallel loops to target hardware constructs. Its output remains `scf.parallel`, so later transforms can still preserve parallel structure.

## Risks
Reductions are explicitly skipped. Tile size zero is rejected by the pass, while missing tile sizes default remaining dimensions to one in the helper. `noMinMaxBounds` emits unsigned less-than checks and changes body placement into an `scf.if`, which may affect later canonicalization. Induction replacement must avoid replacing the newly created index value with itself; the code uses `replaceAllUsesExcept` for this.

## Test/build signals
Tests should include divisible and non-divisible static bounds, dynamic min-bound generation, `noMinMaxBounds` guarded form, multidimensional IV remapping, default tile size for omitted dimensions, zero tile-size pass failure, and reduction loops being skipped. Build coverage requires affine, arith, and SCF utility libraries.

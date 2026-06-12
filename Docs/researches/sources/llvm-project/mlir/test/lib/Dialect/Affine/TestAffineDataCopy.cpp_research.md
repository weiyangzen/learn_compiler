# Research: sources/llvm-project/mlir/test/lib/Dialect/Affine/TestAffineDataCopy.cpp

## Purpose
Defines `test-affine-data-copy`, a FuncOp pass for exercising affine data-copy generation, memref filtering, copy-region generation, and single-iteration promotion utilities.

## Important APIs/Data Structures
- Options include `memref-filter`, `test-generate-copy-for-memregion`, and `capacity-limit`.
- Uses `MemRefRegion`, affine loop utilities, `promoteIfSingleIteration`, and greedy canonicalization patterns.
- `TestAffineDataCopy` runs on `func::FuncOp`.

## Control Flow
The pass optionally finds memrefs matching the filter, computes regions, generates explicit copies for selected regions, and applies cleanup patterns such as promoting single-iteration affine loops. It emits failures when expected regions or copy generation fail.

## Dependencies
- Affine analysis/utils/loop utilities, Func and MemRef dialects, Pass support, greedy pattern rewrite driver, and transform passes.

## Integration Points
- Registered by `registerTestAffineDataCopyPass()`.
- Works with affine loop nests and memref operations in lit tests for data-copy behavior.

## Risks
- Capacity limits and memref filters affect which regions are copied, so tests must set options precisely.
- Promotion and cleanup can mask intermediate-copy IR if tests check the final form only.

## Test/Build Signals
Test signal is generated copy IR and optional region diagnostics under `test-affine-data-copy`; conversion failure is surfaced as pass failure.

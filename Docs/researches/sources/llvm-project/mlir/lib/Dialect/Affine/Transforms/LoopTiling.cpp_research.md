# Research: sources/llvm-project/mlir/lib/Dialect/Affine/Transforms/LoopTiling.cpp

## Purpose
This file implements an affine loop tiling pass over tileable perfect affine loop bands. It selects tile sizes from pass options or a simple memory-footprint model and optionally separates full and partial tiles after tiling.

## Important APIs/data structures
`LoopTiling` derives from `AffineLoopTilingBase`. It uses `getPerfectlyNestedLoops`, `isTilingValid`, `getMemoryFootprintBytes`, `tilePerfectlyNested`, `separateFullTiles`, and `getConstantTripCount`. Important options include `tileSize`, `tileSizes`, `cacheSizeInKiB`, and `separate`. The helper `adjustToDivisorsOfTripCounts` reduces tile sizes to divisors of known trip counts to avoid min/max bounds where possible.

## Control Flow
`getTopLevelTileableBands` scans top-level affine loops in a function, collects maximal perfect nests, and filters them with `isTilingValid`. For each band, `getTileSizes` first honors a scalar tile size option, then an explicit tile-size list, then cache-size behavior: zero cache size means tile size one, unknown footprint means default tile size adjusted to trip-count divisors, and known footprint computes an approximate equal-dimensional reduction factor. `runOnOperation` tiles each band with `tilePerfectlyNested` and, if requested, separates full and partial intra-tile loops.

## Dependencies
The pass depends on affine analysis utilities, affine loop analysis, affine structures, affine loop utilities, affine IR, func ops, and LLVM debug/command-line support.

## Integration Points
Factory functions `createLoopTilingPass(uint64_t)` and `createLoopTilingPass()` expose configured and default construction. Tiling is a common preparatory step for data copy generation, fusion, vectorization, and cache-locality pipelines.

## Risks
The tile-size model is approximate and assumes footprint grows roughly one-to-one with tile sizes along dimensions. Unknown footprints fall back to defaults. Adjusting to trip-count divisors only works for static trip counts and can reduce tile sizes substantially. Tiling failures are debug-logged and skipped rather than signaled.

## Test/build signals
Tests should cover explicit tile size, explicit tile-size lists shorter than loop rank, cache-size zero, unknown and known footprint paths, divisor adjustment, full/partial tile separation, non-tileable bands, and failure/no-op behavior. Build coverage requires affine loop utilities and analysis support.

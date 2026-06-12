# Research: sources/llvm-project/mlir/include/mlir/Interfaces/TilingInterface.td

## Purpose
This TableGen file defines the MLIR interfaces that let operations describe how they are tiled, fused at tile granularity, scalarized, and partially reduced. It intentionally separates loop-generation algorithms from op-specific knowledge of iteration domains, result tiles, and operand/result slice mappings.

## Important APIs/Data Structures
- `TilingInterface` defines `getLoopIteratorTypes`, `getIterationDomain`, `getTiledImplementation`, `getResultTilePosition`, `generateResultTileValue`, operand-tile fusion hooks, `generateScalarImplementation`, and fusable-query hooks.
- `PartialReductionOpInterface` extends `TilingInterface` with `generateInitialTensorForPartialReduction`, `tileToPartialReduction`, `mergeReductions`, and `getPartialResultTilePosition`.
- Return types include `TilingResult`, `MergeResult`, `Range`, `OpFoldResult`, `utils::IteratorType`, and `ReductionTilingStrategy`.

## Control Flow
Generic tiling transforms first query loop iterator types and the iteration domain. For each generated loop tile, they call `getTiledImplementation` and then map tiled results back through `getResultTilePosition`. Tile-and-fuse flows call either `generateResultTileValue` for producer fusion or `getTiledImplementationFromOperandTiles` for consumer fusion, using the corresponding iteration-domain mapping hook when needed. Partial reduction flows create initial tensors, emit partial reductions, and merge them.

## Dependencies
The file includes `mlir/IR/OpBase.td` and relies on C++ declarations from `TilingInterface.h`. It uses MLIR builders, locations, `ValueRange`, `SetVector`, and logical/failure result types in generated signatures.

## Integration Points
Dialect ops implement this interface to participate in tiling transforms such as SCF tiling and transform dialect tiling/fusion operations. The interface is also an extension point for producer-consumer fusion and for lowering structured ops to scalar code after higher-level transformations have completed.

## Risks
Incorrect result tile positions can silently assemble wrong tensor results, especially because overlapping result tiles are documented as undefined behavior. Fusion hooks are mechanism-only and do not decide profitability; callers must avoid transformations that introduce excessive recomputation. The many optional defaults return failure or false, so transforms must handle partial interface implementations robustly.

## Test/Build Signals
ODS generation validates method signatures. Behavioral tests should cover simple tiling, result reconstruction, producer and consumer fusion, scalar implementation generation, negative fusable-query paths, and partial-reduction strategies including merge correctness.

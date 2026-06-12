# Research: sources/llvm-project/mlir/include/mlir/Dialect/OpenACC/OpenACCUtilsTiling.h

## Purpose
`OpenACCUtilsTiling.h` declares helper functions for transforming tiled OpenACC loops. It supports preparation of collapsed loops and construction of tile/element loop nests according to OpenACC `tile` clauses.

## Important APIs/Data Structures
- `uncollapseLoops(LoopOp origLoop, unsigned tileCount, unsigned collapseCount, RewriterBase &rewriter)` expands a loop nest when multiple IVs and tile dimensions require more explicit loop structure.
- `tileACCLoops(SmallVector<LoopOp> &tileLoops, const SmallVector<Value> &tileSizes, int32_t defaultTileSize, RewriterBase &rewriter)` tiles the provided loop nest and returns the outermost tiled loop.
- Unknown `tile(*)` sizes are represented as `-1` in the dialect and resolved to the supplied default tile size.

## Control Flow
The tiling transform creates outer tile loops with steps multiplied by tile sizes, then inner element loops bounded by the original upper bound and tile extent. `uncollapseLoops` prepares the loop structure when collapse count is smaller than tile count.

## Dependencies
The header includes generated `OpenACC.h`, `PatternMatch.h`, and LLVM `SmallVector`. It operates directly on `mlir::acc::LoopOp` with a `RewriterBase`.

## Integration Points
Loop canonicalization, OpenACC loop tiling passes, and host/device lowering can use these helpers before converting `acc.loop` to SCF or GPU launch structure. The utilities complement `OpenACCUtilsLoop.h` by preserving OpenACC loop form while applying tiling.

## Risks
Tiling must preserve iteration coverage for non-unit steps, dynamic bounds, partial tiles, and collapsed nests. Resolving `tile(*)` to a default can affect performance and must be target-appropriate. Rewriter changes need to maintain operand segment and clause metadata on transformed `acc.loop` operations.

## Test/Build Signals
Tests should include one-dimensional and multi-dimensional tiling, `tile(*)`, collapse interactions, non-unit steps, and boundary tiles. Build success confirms the declarations match the implementation and generated `LoopOp` APIs.

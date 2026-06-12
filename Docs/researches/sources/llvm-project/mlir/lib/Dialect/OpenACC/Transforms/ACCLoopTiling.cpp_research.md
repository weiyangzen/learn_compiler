# Research: sources/llvm-project/mlir/lib/Dialect/OpenACC/Transforms/ACCLoopTiling.cpp

## Purpose
Implements OpenACC `tile` clause lowering for `acc.loop`, splitting tiled loop nests into tile loops and element loops with default handling for `tile(*)`.

## Important APIs/data structures
The pattern `ACCLoopTilingImpl` drives rewriting. It uses `acc::LoopOp`, tile operands, collapse values, `acc::uncollapseLoops`, `acc::tileACCLoops`, `OpenACCSupport`, and pass option `defaultTileSize`.

## Control Flow
The pattern only matches loops with tile values. It copies tile sizes, checks that integer tile types are not wider than IV types, emits optimization remarks, removes tile operands and related attributes from the original loop, uncollapses loops when the tile count exceeds collapse count, then delegates structural tiling to `tileACCLoops`. The pass applies the pattern top-down with one greedy iteration.

## Dependencies
Depends on Func, OpenACC analysis/support, OpenACC tiling utilities, pattern rewriting, and LLVM string/debug helpers.

## Integration Points
Uses `OpenACCUtilsTiling.cpp` for actual loop construction and attribute distribution. It should run before lowerings that remove OpenACC loop structure.

## Risks
Only limited type checks are performed; index-width issues are deferred to casting utilities. Remarks are emitted before tiling completes. Collapsed-loop handling depends on `uncollapseLoops` preserving semantics and operand order.

## Test/build signals
Tests should cover one- and multi-dimensional tiling, `tile(*)`, collapsed loops, inclusive upper bounds, gang/worker/vector distribution, tile type mismatch diagnostics, and default tile size remarks.

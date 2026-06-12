# Research: sources/llvm-project/mlir/lib/Dialect/OpenACC/Utils/OpenACCUtilsTiling.cpp

## Purpose
Implements structural utilities used to tile OpenACC loop nests and uncollapse collapsed loops before tiling.

## Important APIs/data structures
Public helpers are `tileACCLoops` and `uncollapseLoops`. Internal helpers include `resolveAndCastTileSize`, `removeWorkerVectorFromLoop`, `createACCLoopFromOriginal`, `createInnerLoop`, and `moveOpsAndReplaceIVs`. It uses `acc::LoopOp`, tile sizes, OpenACC loop attributes, Arith min/add/mul/sub ops, and region-use replacement.

## Control Flow
`tileACCLoops` records original IVs, steps, upper bounds, and inclusive flags, multiplies loop steps by tile sizes, resolves `tile(*)` to a default constant, computes element-loop upper bounds with min operations, creates nested element loops, strips worker/vector attributes from tile loops and inner element loops, then moves the original body into the innermost element loop while replacing IV uses. `uncollapseLoops` builds a nested loop sequence from a collapsed loop when the tile count exceeds collapse count, then moves the original body into the innermost generated loop.

## Dependencies
Depends on OpenACC dialect, Arith dialect and utilities, static value utilities, and region utilities.

## Integration Points
Called by `ACCLoopTiling.cpp` after the pass validates tile operands and clears tile attributes. It preserves or removes loop attributes according to tiling distribution semantics.

## Risks
The `removeWorkerVectorFromLoop` helper uses an `else if`, so a loop with both vector and worker forms only removes vector on that call. Body movement counts operations including the terminator and assumes the source body shape is stable. Inclusive upper-bound and collapse handling are index-order sensitive.

## Test/build signals
Tests should cover static and dynamic tile sizes, `tile(*)`, inclusive bounds, collapsed loops requiring uncollapse, attribute preservation/removal, body movement, IV replacement, and nested tiling order.

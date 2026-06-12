# Research: sources/llvm-project/mlir/lib/Dialect/ArmSME/IR/Utils.cpp

## Purpose
This file implements ArmSME utility routines for tile type validation, tile loop construction, dead tile-op cleanup, and tile type ordering.

## Important APIs/data structures
Important APIs include `getSizeInBytes`, `getSMETileSliceMinNumElts`, `isValidSMETileElementType`, `isValidSMETileVectorType`, `getSMETileType`, `verifyOperationHasValidTileId`, `createLoopOverTileSlices`, `isMultipleOfSMETileVectorType`, `getSMETileTypeForElement`, `eraseTriviallyDeadTileOps`, `isTriviallyCloneableTileOp`, `hasTileResult`, `getTileOpOperand`, and `isTileTypeGreaterOrEqual`.

## Control Flow
Validation utilities check scalable 2-D vector shapes against the minimum streaming vector length and element bitwidth. Tile type classification maps element width to ZA tile categories. Loop creation builds an `scf.for` over `minTileSlices * vector.vscale`, threads the tile as an iter_arg, calls a user callback, and yields the updated tile. Dead-op cleanup walks a function, erases trivially dead ArmSME tile ops, and recursively revisits defining tile ops of erased operands.

## Dependencies
Dependencies are brought through the ArmSME utility header and include ArmSME interfaces, Arith, SCF, Vector, FunctionOpInterface, IR rewriters, and side-effect checks.

## Integration Points
ArmSME transforms use these helpers for tile allocation/legalization, verifier hooks, and cleanup after rewriting.

## Risks
Tile shape logic assumes valid SME element types and scalable dimensions. `getTileOpOperand` asserts at most one tile operand, so op definitions must preserve that invariant.

## Test/build signals
Built in `MLIRArmSMEDialect`. Tests should cover tile vector validation, tile-id verifier diagnostics, loop-over-slices construction, dead tile-op cleanup, and tile type ordering.

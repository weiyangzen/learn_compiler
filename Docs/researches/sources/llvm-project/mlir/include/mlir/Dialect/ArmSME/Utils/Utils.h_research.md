# Research: sources/llvm-project/mlir/include/mlir/Dialect/ArmSME/Utils/Utils.h

## Purpose
This header declares general ArmSME utility functions for tile type sizing, validation, tile-slice loop construction, tile op cleanup, cloneability checks, operand discovery, and tile type ordering.

## Important APIs/Data Structures
It defines `MinStreamingVectorLengthInBits = 128`. APIs include `getSizeInBytes`, `getSMETileSliceMinNumElts`, `isValidSMETileElementType`, `isValidSMETileVectorType`, `getSMETileType`, `verifyOperationHasValidTileId`, `createLoopOverTileSlices`, `isMultipleOfSMETileVectorType`, `getSMETileTypeForElement`, `eraseTriviallyDeadTileOps`, `isTriviallyCloneableTileOp`, `hasTileResult`, `getTileOpOperand`, and `isTileTypeGreaterOrEqual`.

## Control Flow
Passes and conversions call validation helpers before rewriting or lowering. `createLoopOverTileSlices` constructs an `scf.for` over tile slices using a callback to build each iteration body. Cleanup and cloneability helpers inspect tile ops via `ArmSMETileOpInterface`.

## Dependencies
It includes ArmSME enums and op interfaces, SCF ops, builtin types, and function interfaces, plus `<optional>`. It forward declares `Location`, `PatternRewriter`, and `Value`.

## Integration Points
Vector legalization, tile allocation, tile load/store lowering, and ArmSME-to-LLVM conversion use these utilities to reason about legal tile shapes, tile IDs, and loops over ZA slices. They are tied directly to enum/type definitions in `ArmSMEOps.td`.

## Risks
The minimum streaming vector length and tile type tables encode architecture assumptions. Incorrect validity checks can either reject legal SME IR or admit shapes unsupported by lowering. Trivially cloneable/dead tile decisions must respect purity and dependencies.

## Test/Build Signals
Tests should cover tile vector validation for all supported element types, tile ID verification, tile-size multiples, loop construction shape, dead tile erasure, and cloneability rules. Build coverage comes from transform and conversion implementations including this header.

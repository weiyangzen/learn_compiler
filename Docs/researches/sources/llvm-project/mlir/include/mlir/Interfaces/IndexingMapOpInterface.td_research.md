# Research: sources/llvm-project/mlir/include/mlir/Interfaces/IndexingMapOpInterface.td

## Purpose
This TableGen file defines `IndexingMapOpInterface`, an operation interface for connecting an iteration domain to operand index spaces using affine maps. It enables generic loop range, operand subshape, and structured traversal reasoning.

## Important APIs/Data Structures
Important methods are `getIndexingMaps`, `getIndexingMapsArray`, `getMatchingIndexingMap`, `getLoopsToShapesMap`, `getShapesToLoopsMap`, `getStaticOperandShape`, `getStaticLoopRanges`, and extra `verifyImpl`. The interface uses `ArrayAttr`, `AffineMapAttr`, `AffineMap`, `SmallVector<int64_t>`, `OpOperand`, and shaped-type dynamic sentinels.

## Control Flow
The op exposes an array attribute of affine maps. Defaults convert it to `SmallVector<AffineMap>`, index maps by operand number, concatenate maps from loops to shapes, invert permutation maps from shapes back to loops, and compose that inverse with flattened operand shapes to compute static loop ranges.

## Dependencies
The file includes `mlir/IR/OpBase.td`. Default implementations reference affine utilities such as `concatAffineMaps` and `inversePermutation`, as well as op-specific `getShape(opOperand)` behavior expected from implementers or related interfaces.

## Integration Points
Tiling, fusion, distribution, structured transforms, and subview extraction use this interface to determine how loop dimensions project to each operand. It is especially relevant for ops with non-trivial affine traversal orders.

## Risks
The default `getShapesToLoopsMap` only works for permutation-like maps; skewed or ambiguous indexing must override it. `getMatchingIndexingMap` assumes operand-number alignment with map order. `getStaticLoopRanges` asserts that the inverted map exists, so invalid map inference can become an assertion rather than graceful failure.

## Test/Build Signals
Tests should cover matching maps by operand, concatenated loop-to-shape maps, permutation inverse loop range inference, dynamic dimensions, custom non-permutation overrides, and verifier diagnostics for malformed map arrays. Build success requires generated interface code and C++ affine utility availability.

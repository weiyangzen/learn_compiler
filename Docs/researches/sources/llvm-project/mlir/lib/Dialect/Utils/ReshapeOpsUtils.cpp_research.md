# Research: sources/llvm-project/mlir/lib/Dialect/Utils/ReshapeOpsUtils.cpp

## Purpose
Implements reshape, reassociation, slice, collapse-shape simplification, packing metadata, and splat constant reshape helpers shared by structured and tensor-like dialect code.

## Important APIs/data structures
Key APIs include `getReassociationIndicesForReshape`, `getReassociationIndicesForCollapse`, `composeReassociationIndices`, reassociation map/index conversion helpers, `isReassociationValid`, `reshapeLikeShapesAreCompatible`, `getSlicedDimensions`, `getLinearizedDimensions`, `SliceFromCollapseHelper` methods, `getSimplifyCollapseShapeWithRankReducingSliceInfo`, `computePackingMetadata`, and `reshapeConstantSource`. Internally, `ReassociationIndexRange` represents inclusive source-dimension ranges.

## Control Flow
Collapse reassociation discovery scans source and target shapes, matching dynamic target dimensions to dynamic source ranges and static target dimensions to products of static source dimensions. It runs both left-to-right and right-to-left scans, then rejects ambiguous differences except for unit dimensions. Compatibility verification multiplies expanded static dimensions or requires dynamic collapsed dimensions. Slice helpers map collapsed slices back to extract/insert slice parameters. Rank-reducing simplification identifies reassociation segments with a unique non-unit dimension and constructs replacement slice type and optional new reassociation indices. Packing metadata computes inserted inner-dimension positions and reassociation groups.

## Dependencies
Depends on reshape utility headers, affine maps, builders, shaped type interfaces, arrays, small vectors, and optional values.

## Integration Points
Used by reshape verification, canonicalization, slice/collapse transformations, tensor packing utilities, and constant folding for reshape-like ops.

## Risks
The reassociation search is intentionally limited and documents missing backtracking cases. Dynamic dimensions can make reassociation ambiguous, and correctness is preserved by rejecting some potentially valid cases. Several helpers assume ranked tensor types, valid reassociation indices, and consistent slice metadata.

## Test/build signals
Tests should cover static/dynamic collapse reassociation, ambiguous shape rejection, scalar target collapse, composition, map validation, reshape compatibility errors, slice-from-collapse parameters, rank-reducing simplification, packing metadata examples, and splat constant resize folding.

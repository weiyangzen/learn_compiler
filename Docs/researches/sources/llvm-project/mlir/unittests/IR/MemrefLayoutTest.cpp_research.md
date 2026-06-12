# Research: sources/llvm-project/mlir/unittests/IR/MemrefLayoutTest.cpp

## Purpose
This file tests memref layout utilities for computing and checking contiguous trailing dimensions.

## Important APIs/Data Structures
The core APIs are `MemRefType::getNumContiguousTrailingDims` and `MemRefType::areTrailingDimsContiguous`. Test layouts use `StridedLayoutAttr`, `AffineMap::getPermutationMap`, static and dynamic shapes, and `ShapedType::kDynamic`.

## Control Flow
Tests construct memref types with identity, permutation, static strided, dynamic, discontinuous, and unit-dimension layouts. They compare reported contiguous trailing dimension counts and verify `areTrailingDimsContiguous` matches the computed boundary.

## Dependencies
Dependencies include memref dialect IR, affine maps, builders, builtin types, and gtest.

## Integration Points
These utilities inform lowering and optimization decisions that need to know whether trailing memref dimensions are contiguous.

## Risks
One comment labels a dynamic first-dimension edge case, but the constructed shape matches a prior `{2, _, 2}` case. The test still checks the intended continuity rule for dynamic middle dimensions.

## Test/Build Signals
Passing tests signal conservative behavior for unknown affine strides, full contiguity for identity maps, correct discontinuity detection, and unit-dimension tolerance.

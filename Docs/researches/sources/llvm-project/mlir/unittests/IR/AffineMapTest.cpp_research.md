# Research: sources/llvm-project/mlir/unittests/IR/AffineMapTest.cpp

## Purpose
This file tests affine map APIs for replacement with zero results, projected permutation detection, and inverse permutation construction.

## Important APIs/Data Structures
The primary APIs are `AffineMap::replace`, `AffineMap::isProjectedPermutation`, and `inversePermutation`. Tests use `OpBuilder` to create affine constants and dimensions.

## Control Flow
The replacement test invokes `replace` on an empty map. Projected permutation tests construct maps with symbols, constants, duplicate constants, sums, full permutations, and projections. Inverse tests construct maps with repeated and non-dimension results and verify the selected inverse dimensions.

## Dependencies
Dependencies include affine map IR, builders, and gtest.

## Integration Points
These APIs are used by indexing-map analyses, structured op matching, and transformations that require permutation/projection reasoning.

## Risks
The inverse permutation tests encode behavior for repeated dimensions by expecting first usable positions. If inverse semantics change, these expectations are sensitive.

## Test/Build Signals
Passing tests signal correct empty-map handling, projected permutation classification with optional zero constants, and stable inverse map construction for repeated/projection-like maps.

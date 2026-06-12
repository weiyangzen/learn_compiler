# Research: sources/llvm-project/mlir/unittests/Dialect/Utils/IndexingUtilsTest.cpp

## Purpose
This file tests `StaticTileOffsetRange`, a utility for iterating static tile offsets over shaped iteration spaces.

## Important APIs/Data Structures
The main API is `StaticTileOffsetRange(shape, tileShape, order)`, which yields `SmallVector<int64_t>` tile offsets. Tests use `llvm::enumerate` and `llvm::zip` to compare generated offsets against expected vectors.

## Control Flow
Each test constructs a range with fixed shapes, tile sizes, and optional traversal order, then enumerates offsets and checks the expected coordinate for each iteration. One case verifies that the default order matches explicit canonical order.

## Dependencies
The file depends on `mlir/Dialect/Utils/IndexingUtils.h`, LLVM STL extras, and gtest.

## Integration Points
The tests document how indexing utilities handle canonical order, row-major-like permutations, leading-one fill when tile rank is smaller than shape rank, and 3D permutation traversal.

## Risks
The expected offsets are hand-computed inline; a misunderstanding of order semantics could make a test encode the wrong behavior. The tests are static-only and do not cover dynamic shapes.

## Test/Build Signals
Passing tests signal stable offset iteration for tiled static shapes, right-aligned tile shapes, default-order behavior, and multi-dimensional traversal permutations.

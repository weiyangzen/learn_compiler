# Research: sources/llvm-project/mlir/test/lib/Dialect/Affine/TestVectorizationUtils.cpp

## Purpose
Collects Affine vectorization utility tests in one pass, including shape-ratio checks, slicing analysis, affine-map composition, and loop-nest vectorization.

## Important APIs/Data Structures
- `VectorizerTestPass` exposes options for vector-shape ratio, forward/backward slicing, generic slicing, compose maps, and vectorizing affine loop nests.
- Uses `vectorizeAffineLoopNest`, affine nested matchers, slice analysis, and affine-map simplification utilities.
- The file declares/uses test helpers around custom affine-map attributes.

## Control Flow
The pass branches on command-line options and either prints analysis results or mutates affine loop nests with vectorization utilities. For map-composition modes it builds/simplifies affine maps and reports the result.

## Dependencies
- SliceAnalysis, Affine analysis/nested matcher/IR/loop utils/utils, Test dialect, Vector utils, and Pass support.

## Integration Points
- Registered by `registerVectorizerTestPass()`.
- Part of the Affine test library and links with Vector utilities.

## Risks
- Multiple unrelated test modes share a pass, so option combinations can create ambiguous behavior.
- Analysis-output tests are vulnerable to formatting and traversal-order changes.

## Test/Build Signals
Test signals include printed slicing/map data and transformed vectorized affine loop nests.

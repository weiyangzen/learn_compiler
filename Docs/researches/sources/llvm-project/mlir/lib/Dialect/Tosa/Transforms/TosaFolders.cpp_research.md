# Research: sources/llvm-project/mlir/lib/Dialect/Tosa/Transforms/TosaFolders.cpp

## Purpose
Provides constant-folding rewrite patterns and helper routines for TOSA operations. It folds constant transposes, constant reciprocals, and integer reductions into `tosa.const` results, with heuristics to avoid unnecessary tensor duplication.

## Important APIs/data structures
- `applyElementWise` maps dense tensor values into a new dense attribute.
- `transposeType` and `transpose` implement type-specialized element reordering for `ElementsAttr` and `DenseResourceElementsAttr`.
- `TosaFoldConstantTranspose`, `TosaFoldConstantReciprocal`, and `ReduceConstantOptimization` are rewrite patterns.
- Public population functions are `populateTosaConstantReduction`, `populateTosaFoldConstantTransposePatterns`, and `populateTosaFoldConstantReciprocalPatterns`.

## Control Flow
Transpose folding requires a static ranked output, integer/index/float element type, constant input, and a single input defining-op user. It materializes a reordered dense attribute and replaces the transpose. Reciprocal folding checks for a TOSA dense constant float tensor, applies the single-use or splat heuristic, maps `ReciprocalOp::calcOneElement`, and emits a constant. Reduction folding checks for a constant integer input, static result shape, and optional aggressive mode before reducing each output element along the requested axis.

## Dependencies
Depends on TOSA op definitions, conversion utilities for dense resources, MLIR matchers, indexing utilities such as `computeStrides` and `invertPermutationVector`, and LLVM container helpers.

## Integration Points
Patterns are consumed by the layerwise constant-fold pass and can also be populated by other pipelines through the exported population functions. The reduction template relies on TOSA reduce ops exposing `getInput`, `getOutput`, `getAxis`, and `calcOneElement`.

## Risks
Folding large constants can increase memory, so the file uses single-use checks except where aggressive reduction is requested. Transpose support depends on available typed value extraction and returns failure for unsupported element encodings. Reduction folding currently supports integer element types only.

## Test/build signals
Tests should cover dense and resource constants, splats, unsupported attribute types, single-use versus multi-use inputs, and all registered reduce op templates. Build signals include successful instantiation of the explicit `APFloat` template and all TOSA op accessors.

# Research: sources/llvm-project/mlir/include/mlir-c/Dialect/Linalg.h

## Purpose
This header declares C registration, named-op region, and indexing-dimension inference APIs for the Linalg dialect.

## Important APIs/Data Structures
It exposes `mlirLinalgFillBuiltinNamedOpRegion`, contraction/convolution predicates, `MlirLinalgContractionDimensions`, `MlirLinalgConvolutionDimensions`, inference from operations or affine maps, indexing-map attribute access, and dialect registration.

## Control Flow
C clients can fill the region for builtin named Linalg ops, classify operations as contractions or convolutions, infer dimension groups, and retrieve indexing maps. Dimension results are returned as structs of `MlirAttribute` fields.

## Dependencies
Dependencies are `mlir-c/AffineMap.h`, `mlir-c/IR.h`, `mlir-c/Support.h`, and generated Linalg pass declarations.

## Integration Points
It integrates Linalg structured-op analysis with C clients and pass pipelines.

## Risks
Risks include assertions when filling regions for non-builtin named ops, invalid affine-map arrays for inference, and interpreting empty/null dimension attributes incorrectly.

## Test/Build Signals
Build signals are exported declarations, struct ABI stability, and inclusion of `mlir/Dialect/Linalg/Passes.capi.h.inc`.

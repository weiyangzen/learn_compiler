# Research: sources/llvm-project/mlir/lib/Bindings/Python/DialectLinalg.cpp

## Purpose
`DialectLinalg.cpp` exposes helper APIs for Python users of the Linalg dialect. It binds region population for builtin named ops, operation classifiers, indexing-map access, and dimension inference for contraction and convolution operations.

## Important APIs/data structures
- `PyLinalgContractionDimensions` wraps `MlirLinalgContractionDimensions` with `batch`, `m`, `n`, and `k` properties.
- `PyLinalgConvolutionDimensions` wraps `MlirLinalgConvolutionDimensions` with batch/output/filter/input/depth/stride/dilation properties.
- Functions include `fill_builtin_region`, `isa_contraction_op`, `infer_contraction_dimensions`, `infer_contraction_dimensions_from_maps`, `isa_convolution_op`, `infer_convolution_dimensions`, and `get_indexing_maps`.

## Control Flow
The module binds functions and simple value classes during initialization. Inference functions call C APIs and treat an all-null result as no inference, returning `None` instead of an object. The map-based contraction helper converts Python `PyAffineMap` values to a C vector before calling the C inference API. `get_indexing_maps` returns `None` if the operation lacks the attribute.

## Dependencies
- `mlir-c/Dialect/Linalg.h` provides classifiers, region population, and inference APIs.
- `mlir-c/IR.h` supplies operation and attribute handles.
- `IRAttributes.h` and `IRCore.h` provide `PyArrayAttribute`, `PyAffineMap`, and `PyOperationBase` wrappers.

## Integration Points
This module supports Python code generation and inspection for Linalg named/generic operations. It bridges operation-level Linalg analysis from C++ into Python and returns MLIR attribute wrappers that can be combined with affine and attribute bindings.

## Risks
- Empty-result detection relies on null attributes in every field; changes to the C API sentinel convention would require wrapper updates.
- `fill_builtin_region` assumes the operation is a builtin named Linalg op; misuse is delegated to the C API.
- Map-based inference returns `None` for empty input without calling the C API, which is user-visible behavior.

## Test/build signals
Runtime tests should construct representative Linalg contraction and convolution ops, verify classifier results, check inferred dimension properties, verify `None` on non-matching ops, and ensure region population produces expected regions. Build failures point to Linalg C API drift.

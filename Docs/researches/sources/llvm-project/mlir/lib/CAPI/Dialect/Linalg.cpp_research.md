# Research: sources/llvm-project/mlir/lib/CAPI/Dialect/Linalg.cpp

## Purpose
This file registers Linalg, builds builtin named-op regions, and exposes contraction/convolution/indexing-map introspection helpers.

## Important APIs/data structures
Region building obtains the named-op region builder from `LinalgDialect`, creates a block with element types/locations from operands, and invokes the builder. Dimension helpers call linalg inference routines and return DenseI32/DenseI64 array attributes in result structs. Exported/wrapped functions include `mlirLinalgFillBuiltinNamedOpRegion`, `mlirLinalgIsAContractionOp`, `mlirLinalgInferContractionDimensions`, `mlirLinalgInferContractionDimensionsFromMaps`, `mlirLinalgIsAConvolutionOp`, `mlirLinalgInferConvolutionDimensions`, `mlirLinalgGetIndexingMapsAttribute`.

## Control Flow
C API calls unwrap opaque handles, cast or dyn_cast them to the expected C++ type, call the dialect factory/query/helper, and wrap the result back into C API handles. For inference helpers, invalid or non-Linalg inputs return empty result structs; successful inference materializes result dimensions as MLIR dense array attributes.

## Dependencies
Direct includes are `mlir-c/Dialect/Linalg.h`, `mlir/CAPI/AffineMap.h`, `mlir/CAPI/Registration.h`, `mlir/Dialect/Linalg/IR/Linalg.h`. The file depends on MLIR C API wrap/unwrap conventions, LLVM casting utilities where included, and the dialect C++ IR classes named by the wrappers.

## Integration Points
The file is compiled into its per-dialect C API library declared by `lib/CAPI/Dialect/CMakeLists.txt`. It is consumed by C bindings and other language bindings that need dialect registration plus selected dialect-specific type/attribute/helper APIs.

## Risks
Risks include C/C++ enum drift, unchecked casts on invalid opaque handles, mismatched array lengths from C callers, optional/null attribute handling, and ABI/API drift when the underlying dialect type or attribute signatures change. For callback-based interfaces, lifetime and destructor callback behavior are especially important.

## Test/build signals
Build should compile the corresponding `MLIRCAPI*` dialect library and link against the dialect implementation. Tests should register/load the dialect, construct each exposed type/attribute through the C API, query round-tripped fields, and cover invalid/null optional paths where the wrapper explicitly handles them.


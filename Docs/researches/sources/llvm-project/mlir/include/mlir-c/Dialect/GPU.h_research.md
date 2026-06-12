# Research: sources/llvm-project/mlir/include/mlir-c/Dialect/GPU.h

## Purpose
This header declares C registration, type, attribute, and pass APIs for the GPU dialect.

## Important APIs/Data Structures
It registers `GPU`/`gpu`, exposes `GPUAsyncTokenType`, and declares `GPUObjectAttr` constructors/accessors for target, format, object data, optional properties, and optional kernels.

## Control Flow
C clients register/load the dialect, create async token types, package binary/object data into GPU object attributes, and inspect optional attribute fields through `HasProperties` and `HasKernels` predicates.

## Dependencies
Dependencies are `mlir-c/IR.h`, `mlir-c/Support.h`, and generated GPU transform pass declarations.

## Integration Points
It integrates GPU object metadata and GPU passes into C API pipelines, especially codegen flows that need to carry compiled target objects.

## Risks
Risks include mismatched format values, object string lifetime assumptions, missing optional-field checks before access, and generated pass include availability.

## Test/Build Signals
Build signals are successful pass `.inc` inclusion and exported declarations. Tests should cover object attributes with and without kernels/properties.

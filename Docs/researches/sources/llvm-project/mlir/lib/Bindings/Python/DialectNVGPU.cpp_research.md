# Research: sources/llvm-project/mlir/lib/Bindings/Python/DialectNVGPU.cpp

## Purpose
`DialectNVGPU.cpp` exposes the NVGPU tensor map descriptor type to Python. It provides a concrete MLIR Python type wrapper around the NVGPU C API constructor.

## Important APIs/data structures
- `TensorMapDescriptorType` subclasses `PyConcreteType`.
- Type identity is provided by `mlirTypeIsANVGPUTensorMapDescriptorType` and the dialect type name from `mlirNVGPUTensorMapDescriptorTypeGetName`.
- Static `get(tensor_type, swizzle, l2promo, oob_fill, interleave, context=None)` constructs the type.

## Control Flow
Module import binds `TensorMapDescriptorType`. The Python constructor receives a tensor/memref type and integer mode parameters, then calls `mlirNVGPUTensorMapDescriptorTypeGet` with the resolved context and returns the wrapped type.

## Dependencies
- `mlir-c/Dialect/NVGPU.h` supplies the NVGPU type C API.
- `mlir-c/IR.h` supplies core handles.
- `IRCore.h`, `Nanobind.h`, and `NanobindAdaptors.h` provide Python binding support.

## Integration Points
The binding is used by Python code that constructs or inspects NVGPU IR involving tensor map descriptors. It integrates into MLIR Python dialect imports as `_mlirDialectsNVGPU`.

## Risks
- Integer parameters are untyped in the wrapper and rely on C API/dialect verification for semantic validity.
- The constructor accepts a default context even though the tensor type already has a context; mismatches may be confusing if the C API does not enforce consistency.
- API churn in NVGPU descriptor options will require matching Python signature updates.

## Test/build signals
Tests should import the NVGPU dialect module, construct a descriptor with representative options, round-trip through printing/parsing if supported, and verify downcasting from generic `Type`. Compilation validates the C API symbols.

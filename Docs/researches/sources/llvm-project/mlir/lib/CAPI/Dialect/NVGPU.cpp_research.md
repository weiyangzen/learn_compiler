# Research: sources/llvm-project/mlir/lib/CAPI/Dialect/NVGPU.cpp

## Purpose
This file registers NVGPU and exposes tensor-map descriptor type construction/accessors.

## Important APIs/data structures
The constructor casts the tensor memory reference type to `MemRefType` and converts integer enum values to tensor-map swizzle, L2 promotion, OOB, and interleave enum kinds. Exported/wrapped functions include `mlirTypeIsANVGPUTensorMapDescriptorType`, `mlirNVGPUTensorMapDescriptorTypeGet`, `mlirNVGPUTensorMapDescriptorTypeGetName`.

## Control Flow
C API calls unwrap opaque handles, cast or dyn_cast them to the expected C++ type, call the dialect factory/query/helper, and wrap the result back into C API handles. Most functions are straight-line wrappers with assertions or casts enforcing that the caller passed a handle of the documented kind.

## Dependencies
Direct includes are `mlir-c/Dialect/NVGPU.h`, `mlir/CAPI/Registration.h`, `mlir/Dialect/NVGPU/IR/NVGPUDialect.h`, `mlir/IR/BuiltinTypes.h`. The file depends on MLIR C API wrap/unwrap conventions, LLVM casting utilities where included, and the dialect C++ IR classes named by the wrappers.

## Integration Points
The file is compiled into its per-dialect C API library declared by `lib/CAPI/Dialect/CMakeLists.txt`. It is consumed by C bindings and other language bindings that need dialect registration plus selected dialect-specific type/attribute/helper APIs.

## Risks
Risks include C/C++ enum drift, unchecked casts on invalid opaque handles, mismatched array lengths from C callers, optional/null attribute handling, and ABI/API drift when the underlying dialect type or attribute signatures change. For callback-based interfaces, lifetime and destructor callback behavior are especially important.

## Test/build signals
Build should compile the corresponding `MLIRCAPI*` dialect library and link against the dialect implementation. Tests should register/load the dialect, construct each exposed type/attribute through the C API, query round-tripped fields, and cover invalid/null optional paths where the wrapper explicitly handles them.


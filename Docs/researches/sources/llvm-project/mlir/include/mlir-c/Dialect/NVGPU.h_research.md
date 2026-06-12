# Research: sources/llvm-project/mlir/include/mlir-c/Dialect/NVGPU.h

## Purpose
This header declares C registration and tensor-map descriptor type APIs for the NVGPU dialect.

## Important APIs/Data Structures
It registers `NVGPU`/`nvgpu` and exposes `mlirTypeIsANVGPUTensorMapDescriptorType`, `mlirNVGPUTensorMapDescriptorTypeGet`, and `mlirNVGPUTensorMapDescriptorTypeGetName`.

## Control Flow
C clients register/load the dialect, create tensor-map descriptor types from a tensor memref type plus swizzle, L2 promotion, out-of-bounds fill, and interleave parameters, and classify existing types.

## Dependencies
Dependencies are `mlir-c/IR.h`, `mlir-c/Support.h`, and generated NVGPU transform pass declarations.

## Integration Points
It integrates NVGPU-specific descriptor typing and passes into C API codegen flows.

## Risks
Risks include invalid integer mode values and incompatible tensor memref type inputs. The header does not expose detailed enum wrappers for the integer mode parameters.

## Test/Build Signals
Build signals are successful inclusion of `mlir/Dialect/NVGPU/Transforms/Passes.capi.h.inc` and exported type declarations.

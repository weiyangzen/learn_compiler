# Research: sources/llvm-project/mlir/include/mlir/Dialect/NVGPU/Transforms/Passes.h

## Purpose
Provides public NVGPU pass declarations and pass registration.

## Important APIs/data structures
Includes `mlir/Pass/Pass.h`, generated pass declarations via `GEN_PASS_DECL`, declares `std::unique_ptr<Pass> createOptimizeSharedMemoryPass()`, and includes generated registration via `GEN_PASS_REGISTRATION`.

## Control flow
No pass logic is implemented locally. Generated declarations expose constructors and registration functions to compiler pipelines.

## Dependencies
Depends on generated `mlir/Dialect/NVGPU/Transforms/Passes.h.inc` and MLIR pass infrastructure.

## Integration points
Pipelines use this header to register and instantiate NVGPU passes, especially shared-memory optimization.

## Risks
The manually declared `createOptimizeSharedMemoryPass` must match the constructor named in `Passes.td`. Generated macro namespace placement must remain consistent.

## Test/build signals
Compilation, pass registration, and availability of `nvgpu-optimize-shared-memory` in pass pipelines are key signals.

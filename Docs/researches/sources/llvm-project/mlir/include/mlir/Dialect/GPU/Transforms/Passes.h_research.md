# Research: sources/llvm-project/mlir/include/mlir/Dialect/GPU/Transforms/Passes.h

## Purpose
Exposes generated GPU transform pass declarations, pass registration, and reusable rewrite pattern population functions.

## Important APIs/data structures
Generated declarations come from `Passes.h.inc`. Manual APIs populate rewrite patterns for global ids, subgroup ids, shuffles, all-reduce, subgroup-reduce breakdown/lowering to shuffle or AMDGPU DPP, memref decomposition, barrier elimination, and AMDGPU shuffle promotion. `gpu::transformGpuModulesToBinaries` serializes nested GPU modules into `gpu.binary` ops.

## Control flow
Clients build `RewritePatternSet`s using population functions, then apply them through passes or transform ops. Binary transformation walks GPU modules, asks target attributes to serialize, and emits binary ops using a chosen offloading handler and `TargetOptions`.

## Dependencies
Includes AMDGPU chipset utilities, GPU dialect declarations, GPU utils, pattern matching, pass infrastructure, and generated pass declarations. It forward declares LLVM target/module classes and MLIR conversion types.

## Integration points
Pattern descriptor transform ops in `GPUTransformOps.td` call these population APIs. Passes declared in `Passes.td` are registered via generated macros included here.

## Risks
Subgroup lowering requires correct subgroup size, shuffle bitwidth, and clustered/non-clustered separation. Target-specific AMDGPU DPP patterns require a valid chipset. Binary serialization depends on registered target attributes.

## Test/build signals
Build should generate `Passes.h.inc` first. Tests should verify pass registration, individual pattern effects, subgroup lowering variants, barrier elimination, and GPU module to binary transformation.

# Research: sources/llvm-project/mlir/include/mlir/Conversion/VectorToGPU/VectorToGPU.h

## Purpose

This header declares APIs for converting Vector dialect operations to GPU or NVGPU MMA-oriented operations.

## Important APIs and Data Structures

The generated pass declaration is selected with `GEN_PASS_DECL_CONVERTVECTORTOGPU`. Public APIs are `populatePrepareVectorToMMAPatterns(RewritePatternSet &, bool useNvGpu = false)`, `convertVectorToMMAOps(RewriterBase &, Operation *)`, `convertVectorToNVVMCompatibleMMASync(RewriterBase &, Operation *)`, and `createConvertVectorToGPUPass(bool useNvGpu = false)`.

## Control Flow

Preparation patterns canonicalize vector operations into MMA-friendly forms. Conversion routines rewrite a slice of operations under a root operation to GPU WMMA or NVVM-compatible MMA sync paths, leaving non-convertible vector operations untouched. The pass wraps this behavior and can target NVGPU when requested.

## Dependencies

The header includes `mlir/IR/PatternMatch.h`. Semantic dependencies include Vector, GPU, NVGPU, NVVM-compatible lowering paths, memref, affine, and rewrite infrastructure.

## Integration Points

This conversion feeds GPU matrix-multiply lowering paths and can be sequenced before GPU-to-NVVM or GPU-to-LLVM conversion.

## Risks

Only slices that are legally convertible to MMA should be rewritten; mixed converted/unconverted vector IR must remain valid. The `useNvGpu` option changes target dialect and downstream requirements.

## Test and Build Signals

Build signals include pass factory and generated declaration compilation. Test signals include vector contract/transfer patterns becoming GPU or NVGPU MMA operations and unsupported vector operations remaining well-formed.

# Research: sources/llvm-project/mlir/lib/Dialect/GPU/TransformOps/CMakeLists.txt

## Purpose

`CMakeLists.txt` defines the `MLIRGPUTransformOps` library that builds GPU-specific transform dialect operations and their shared utilities.

## Important APIs/data structures

- `add_mlir_dialect_library(MLIRGPUTransformOps ...)` declares the target.
- Source files are `GPUTransformOps.cpp` and `Utils.cpp`.
- `DEPENDS` lists generated GPU transform op, device mapping interface, and GPU device mapper enum targets.
- Public link libraries include GPU dialect/transforms, IR, parser, side-effect interfaces, transform dialect, vector dialect/transforms, and GPU conversion-pattern providers.

## Control Flow

CMake configures a dialect library from the two transform-op implementation files, ensures generated headers are available before compilation, and exposes required link dependencies to downstream users of the transform extension.

## Dependencies

The target depends on generated transform op definitions and device mapping metadata. It links with GPU dialect/transforms, transform infrastructure, parser/IR libraries, vector support, and conversion pattern libraries for AMDGPU-to-ROCDL, GPU-to-NVVM, GPU-to-ROCDL, and NVGPU-to-NVVM.

## Integration Points

This library provides the registration and implementation of GPU transform dialect extensions used by transform scripts to apply GPU rewrite patterns, conversion patterns, and `scf.forall` mapping to GPU blocks/threads.

## Risks

The CMake dependency list must track generated TableGen outputs and every conversion-pattern provider used in `GPUTransformOps.cpp`. Missing generated dependencies can cause parallel-build races; missing link libraries can cause unresolved symbols in transform-capable tools.

## Test/build signals

Build signals are successful generation and linkage of `MLIRGPUTransformOps`. Test signals include transform dialect extension registration, parsing GPU transform ops, and applying GPU conversion/rewrite patterns from a tool that links this library.


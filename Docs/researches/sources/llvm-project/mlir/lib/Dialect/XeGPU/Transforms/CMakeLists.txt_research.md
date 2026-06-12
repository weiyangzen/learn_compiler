# Research: sources/llvm-project/mlir/lib/Dialect/XeGPU/Transforms/CMakeLists.txt

## Purpose

This CMake file defines the `MLIRXeGPUTransforms` library, collecting XeGPU transformation passes and rewrite pattern implementations.

## Important APIs/data structures

- The target is declared with `add_mlir_dialect_library(MLIRXeGPUTransforms ...)`.
- Sources include `XeGPUArrayLengthOptimization.cpp`, blocking, subgroup/workgroup distribution, unroll, layout propagation, vector linearization, peephole optimization, and layout implementation files.
- It depends on generated `MLIRXeGPUPassIncGen`.
- Public link dependencies include affine utils, IR, index, memref, XeGPU dialect, pass infrastructure, transforms, GPU, XeGPU utils, GPU utils, and vector transforms.

## Control Flow

CMake registers all XeGPU transform source files into one dialect transform library, ensures generated pass declarations are available, exposes the XeGPU include directory, and links the MLIR libraries used by the pass implementations.

## Dependencies

The transform library depends on the XeGPU dialect and utility libraries plus generic MLIR pass, transform, GPU, memref, index, affine, and vector transform infrastructure. Each source file contributes its own pass or rewrite patterns under this shared target.

## Integration Points

`MLIRXeGPUTransforms` is consumed by pass registration code and by `MLIRXeGPUTransformOps`, which invokes XeGPU transform behavior from transform dialect operations. It is the build container for array-length optimization and other XeGPU layout/distribution passes.

## Risks

Because many transform sources share one library target, adding a source with a new dialect dependency requires updating this CMake file. Missing generated pass dependencies can break parallel builds. Removing a source from this list silently removes its pass implementation from the library even if headers still declare it.

## Test/build signals

Signals include successful clean parallel builds, generated pass declarations available before compilation, and pass pipeline tests that can load and run XeGPU transform passes. Link failures in tools that register XeGPU passes often indicate missing dependencies here.

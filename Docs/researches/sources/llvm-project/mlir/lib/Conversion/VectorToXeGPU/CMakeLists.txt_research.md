# Research: sources/llvm-project/mlir/lib/Conversion/VectorToXeGPU/CMakeLists.txt

## Purpose

This CMake file declares the `MLIRVectorToXeGPU` conversion library, which builds the Vector-to-XeGPU lowering implementation.

## Important APIs/data structures

- `add_mlir_conversion_library(MLIRVectorToXeGPU ...)` defines the library target.
- `VectorToXeGPU.cpp` is the only source in the target.
- `ADDITIONAL_HEADER_DIRS` points at the public `mlir/Conversion/VectorToXeGPU` include directory.
- `DEPENDS MLIRConversionPassIncGen` ensures generated conversion pass declarations exist before compilation.
- Public link libraries include Arith, MemRef, Transform, Vector, VectorToGPU, XeGPU dialect, and XeGPU utilities.

## Control Flow

At configure time, the file registers a single MLIR conversion component. At build time, CMake compiles `VectorToXeGPU.cpp`, waits for generated pass headers, and links the listed public dependencies so downstream targets can use the conversion patterns and pass.

## Dependencies

The target links:

- `MLIRArithDialect`
- `MLIRMemRefDialect`
- `MLIRTransforms`
- `MLIRVectorDialect`
- `MLIRVectorToGPU`
- `MLIRXeGPUDialect`
- `MLIRXeGPUUtils`

These match the implementation's use of vector transfer/load/store/contraction rewrites, memref metadata extraction, MMA preparation patterns, and XeGPU op construction.

## Integration Points

The library is consumed by conversion pipelines that lower Vector dialect operations into XeGPU dialect operations before later XeGPU-to-XeVM or lower-level lowering. The `MLIRVectorToGPU` dependency is needed because the pass also registers vector-to-MMA preparation patterns.

## Risks

- Removing `MLIRVectorToGPU` breaks the pass path that calls MMA preparation pattern population.
- Missing `MLIRXeGPUUtils` would break helpers for chip strings, shared memory recognition, and matrix layout checks used by the implementation.
- Since this target exposes dependencies publicly, dependency drift can affect downstream link surfaces.

## Test/build signals

Build success of `MLIRVectorToXeGPU` verifies generated pass availability and all dialect utility links. Conversion tests should exercise transfer read/write, vector load/store, gather/scatter, and contraction lowering into XeGPU ops, including chip-dependent scattered versus block lowering behavior.

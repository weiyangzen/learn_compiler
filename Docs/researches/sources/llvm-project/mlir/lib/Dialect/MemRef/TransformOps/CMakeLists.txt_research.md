# Research: sources/llvm-project/mlir/lib/Dialect/MemRef/TransformOps/CMakeLists.txt

## Purpose

This CMake file defines the `MLIRMemRefTransformOps` dialect library. It builds the implementation of MemRef transform dialect extension operations and wires in the generated transform op declarations.

## Important APIs/data structures

- `add_mlir_dialect_library(MLIRMemRefTransformOps ...)` creates the library target.
- `MemRefTransformOps.cpp` is the sole compiled source in this target.
- `ADDITIONAL_HEADER_DIRS` points at `${MLIR_MAIN_INCLUDE_DIR}/mlir/Dialect/MemRef/TransformOps`.
- `DEPENDS MLIRMemRefTransformOpsIncGen` ensures generated transform op code is available.
- `LINK_LIBS PUBLIC` exposes required dialect, conversion, interface, and transform libraries to users of this target.

## Control Flow

The file is declarative build configuration. CMake first defines the target and source list, then adds include/header metadata, then declares the generated-code dependency, and finally links public dependencies.

## Dependencies

The target links Affine, Arith, IR, LLVM common conversion, LLVM dialect, loop-like interface, MemRef dialect, MemRef transforms, NVGPU, Transform dialect, Vector dialect, and Vector transforms. These dependencies match the implementation needs of `MemRefTransformOps.cpp`.

## Integration Points

This target is the build unit that makes MemRef transform ops available to the rest of MLIR. Consumers linking `MLIRMemRefTransformOps` also receive the public link dependencies needed by generated transform op registration and implementations.

## Risks

Missing generated-code dependencies can cause parallel build races. Missing public link libraries can surface as downstream link failures because transform op implementations call into MemRef transform utilities, data layout conversion, vector transforms, and dialect registration APIs.

## Test/build signals

The main signal is successful configuration and compilation of `MLIRMemRefTransformOps`. Link failures involving transform op registration, LLVM type converter use, MemRef transform utility calls, or vector transfer optimization indicate this target's dependency list may be incomplete.

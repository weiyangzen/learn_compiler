# Research: sources/llvm-project/mlir/test/lib/Dialect/XeGPU/CMakeLists.txt

## Purpose
This CMake fragment defines the MLIR XeGPU test pass library used by XeGPU dialect transform tests. It compiles the local test transform implementation without adding it to the shared `libMLIR` aggregate.

## Important APIs/Data Structures
- `add_mlir_dialect_library(MLIRXeGPUTestPasses ...)` creates the test dialect library target.
- `EXCLUDE_FROM_LIBMLIR` marks the target as test-only.
- `mlir_target_link_libraries` lists public dependencies required by the pass implementation.

## Control Flow
CMake creates `MLIRXeGPUTestPasses` from `TestXeGPUTransforms.cpp`, then attaches all needed MLIR libraries as public link dependencies.

## Dependencies
The target links `MLIRAffineUtils`, `MLIRIR`, `MLIRMemRefDialect`, `MLIRXeGPUDialect`, `MLIRPass`, `MLIRTransforms`, `MLIRGPUDialect`, and `MLIRXeGPUTransforms`.

## Integration Points
The library is consumed by MLIR test tools that register test passes for XeGPU transform lit tests. It is scoped to the test build and excluded from the production MLIR shared library.

## Risks
Missing or stale link dependencies cause unresolved symbols when XeGPU transform APIs change. Over-broad public dependencies can also hide missing includes in the implementation file.

## Test/Build Signals
The key signal is a successful build of `MLIRXeGPUTestPasses` and successful execution of tests that invoke the registered `test-xegpu-*` passes.

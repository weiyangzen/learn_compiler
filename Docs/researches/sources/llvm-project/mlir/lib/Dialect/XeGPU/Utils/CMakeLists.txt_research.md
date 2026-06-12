# Research: sources/llvm-project/mlir/lib/Dialect/XeGPU/Utils/CMakeLists.txt

## Purpose
This CMake file defines the `MLIRXeGPUUtils` dialect utility library. It packages `XeGPUUtils.cpp` as a reusable support library for XeGPU transforms and utilities.

## Important APIs/data structures
- `add_mlir_dialect_library(MLIRXeGPUUtils ...)` creates the MLIR dialect library target.
- `ADDITIONAL_HEADER_DIRS` points consumers at `mlir/Dialect/XeGPU/Utils`.
- Public link libraries are `MLIRIR`, `MLIRSCFTransforms`, `MLIRGPUDialect`, `MLIRXeVMDialect`, and `MLIRXeGPUDialect`.

## Control Flow
CMake registers one source file, declares the header include root, and attaches public link dependencies. There is no conditional logic in this file.

## Dependencies
The utility target depends on core MLIR IR, SCF transform helpers, GPU dialect, XeVM dialect, and XeGPU dialect. These match `XeGPUUtils.cpp`, which manipulates layout attributes, SCF structural conversion, GPU ops, and XeVM target attributes.

## Integration Points
Other XeGPU transform libraries can link `MLIRXeGPUUtils` to use layout propagation, vector shape helpers, reduction helpers, and chip-query utilities. The public dependency declarations make downstream CMake targets inherit the required dialect libraries.

## Risks
Because all link dependencies are public, changing this list can affect downstream targets. Missing `MLIRSCFTransforms` or dialect dependencies would surface as link failures for transforms that call SCF conversion helpers or reference GPU/XeVM/XeGPU classes.

## Test/build signals
The primary signal is successful configuration and linking of `MLIRXeGPUUtils` and any XeGPU transform target that consumes it. Build failures would likely be unresolved symbols or missing generated/include paths rather than runtime test failures.

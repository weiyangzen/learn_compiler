# Research: sources/llvm-project/mlir/lib/Conversion/ArithToAMDGPU/CMakeLists.txt

## Purpose
This CMake file defines the `MLIRArithToAMDGPU` conversion library target for the Arith-to-AMDGPU lowering implementation.

## Important APIs/data structures
The important build API is `add_mlir_conversion_library`. The target contains `ArithToAMDGPU.cpp`, advertises the conversion header directory, depends on generated conversion pass declarations, and links the MLIR dialect and transform libraries needed by the implementation.

## Control Flow
CMake registers a single conversion library target. During configuration it records source files, include roots, generated pass dependencies, LLVM core linkage, and public MLIR libraries. During the build, `MLIRConversionPassIncGen` must be available before compiling the source.

## Dependencies
The target depends on `MLIRConversionPassIncGen`, links LLVM `Core`, and publicly links `MLIRAMDGPUDialect`, `MLIRAMDGPUUtils`, `MLIRArithDialect`, `MLIRArithUtils`, `MLIRVectorDialect`, `MLIRPass`, and `MLIRTransforms`.

## Integration Points
Other MLIR libraries and tools link against `MLIRArithToAMDGPU` to obtain the pass and pattern population implementation. The public linkage exposes its dialect dependencies transitively to consumers.

## Risks
If a source dependency adds a new dialect or utility without updating this file, downstream builds may fail at link time. The target currently links LLVM `Core`; missing or overbroad component linkage should be checked when the implementation changes.

## Test/build signals
The main signal is successful build of `MLIRArithToAMDGPU` and tools that link conversion passes, such as `mlir-opt`. Link errors around AMDGPU utilities, vector ops, or generated pass symbols point to this file.

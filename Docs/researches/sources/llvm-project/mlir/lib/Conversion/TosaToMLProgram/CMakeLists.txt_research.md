# Research: sources/llvm-project/mlir/lib/Conversion/TosaToMLProgram/CMakeLists.txt

## Purpose
This CMake file defines the `MLIRTosaToMLProgram` conversion library for lowering TOSA variable operations to the MLProgram dialect.

## Important APIs/data structures
The file uses `add_mlir_conversion_library` with `TosaToMLProgram.cpp` and `TosaToMLProgramPass.cpp`. It depends on generated conversion pass declarations via `MLIRConversionPassIncGen`.

## Control Flow
There is no runtime control flow. During the build, CMake creates a public MLIR conversion target and links the required dialect and support libraries.

## Dependencies
The target links `MLIRIR`, `MLIRMLProgramDialect`, `MLIRPass`, `MLIRTosaDialect`, `MLIRTosaTransforms`, and `MLIRSupport`. Header directories include TOSA dialect and MLIR IR include roots.

## Integration Points
Consumers link this library to access the TOSA-to-MLProgram pass and pattern population function for converting TOSA variables.

## Risks
The conversion is small but depends on both TOSA and MLProgram symbols. Omitting `MLIRMLProgramDialect` or generated pass dependencies would surface as compile or link errors.

## Test/build signals
The primary signal is successful build of `MLIRTosaToMLProgram`. Tests should invoke the pass on modules containing TOSA variable, read, and write operations and verify MLProgram global/load/store output.

# Research: sources/llvm-project/mlir/lib/Conversion/TosaToSCF/CMakeLists.txt

## Purpose
This CMake file defines the `MLIRTosaToSCF` conversion library for lowering TOSA control-flow and scatter operations to SCF and Tensor operations.

## Important APIs/data structures
The build rule uses `add_mlir_conversion_library` with `TosaToSCF.cpp` and `TosaToSCFPass.cpp`, and depends on `MLIRConversionPassIncGen`.

## Control Flow
There is no runtime flow. The CMake target collects the implementation and pass wrapper into one linkable library.

## Dependencies
The target links `MLIRIR`, `MLIRSCFDialect`, `MLIRPass`, `MLIRTensorDialect`, `MLIRTosaDialect`, `MLIRTosaTransforms`, and `MLIRSupport`.

## Integration Points
The library exposes the TOSA-to-SCF pass and pattern population function for pipelines that lower TOSA control flow before or alongside tensor/linalg lowering.

## Risks
The implementation uses Arith operations in the source file even though the CMake link list does not explicitly name `MLIRArithDialect`; this may be satisfied transitively today, but direct dependency drift could expose a link issue.

## Test/build signals
Build success of `MLIRTosaToSCF` and pass tests for `tosa.if`, `tosa.while`, and `tosa.scatter` are the main signals.

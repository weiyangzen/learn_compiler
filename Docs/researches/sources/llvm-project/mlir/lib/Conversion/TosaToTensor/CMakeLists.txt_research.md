# Research: sources/llvm-project/mlir/lib/Conversion/TosaToTensor/CMakeLists.txt

## Purpose
This CMake file defines the `MLIRTosaToTensor` conversion library for lowering TOSA shape/tensor manipulation operations to the Tensor dialect.

## Important APIs/data structures
The build API is `add_mlir_conversion_library`. The library sources are `TosaToTensor.cpp` and `TosaToTensorPass.cpp`, with generated pass dependency `MLIRConversionPassIncGen`.

## Control Flow
CMake configures a public conversion library target and links the Tensor, TOSA, pass, IR, support, and transform dependencies needed by the implementation.

## Dependencies
Public link dependencies are `MLIRTensorDialect`, `MLIRTensorUtils`, `MLIRIR`, `MLIRPass`, `MLIRTosaDialect`, `MLIRTosaTransforms`, and `MLIRSupport`.

## Integration Points
The target is linked by tools or aggregate libraries that need the TOSA-to-Tensor pass and pattern population APIs.

## Risks
The implementation also uses Arith operations. If Arith is not provided transitively in a particular build configuration, direct dependency declarations may need adjustment.

## Test/build signals
Successful build of `MLIRTosaToTensor` is the baseline signal. Conversion tests should exercise concat, reshape, slice, and pad lowering.

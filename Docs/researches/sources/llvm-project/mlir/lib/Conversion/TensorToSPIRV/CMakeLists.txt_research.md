# Research: sources/llvm-project/mlir/lib/Conversion/TensorToSPIRV/CMakeLists.txt

## Purpose
This CMake file defines the `MLIRTensorToSPIRV` conversion library.

## Important APIs/data structures
The target contains `TensorToSPIRV.cpp` and `TensorToSPIRVPass.cpp`, adds SPIR-V and IR header directories, and depends on generated conversion pass declarations.

## Control Flow
CMake registers the conversion library and links companion SPIR-V, Func, Arith, Tensor, support, transform, pass, and IR libraries.

## Dependencies
Linked dependencies include MLIRArithToSPIRV, MLIRFuncToSPIRV, MLIRIR, MLIRPass, MLIRSPIRVDialect, MLIRSPIRVConversion, MLIRSupport, MLIRTransformUtils, and MLIRTensorDialect.

## Integration Points
The target provides tensor-to-SPIR-V pattern population and a pass that also pulls in Arith and Func SPIR-V conversions.

## Risks
The conversion implemented by the source is narrow and threshold-driven, so link success does not imply broad Tensor dialect support.

## Test/build signals
Build validates both source files and generated pass declarations. Runtime tests should include `tensor.extract` from small static constant tensors and rejection of unsupported tensors.

# Research: sources/llvm-project/mlir/lib/Conversion/MathToLLVM/CMakeLists.txt

## Purpose
This CMake file defines the `MLIRMathToLLVM` conversion library for lowering Math dialect operations to LLVM dialect operations and intrinsics.

## Important APIs/data structures
`add_mlir_conversion_library` creates a target from `MathToLLVM.cpp`, exports the MathToLLVM include directory, and depends on `MLIRConversionPassIncGen`.

## Control flow
CMake assembles the single-source conversion library, links LLVM `Core`, and publishes the LLVM common conversion and dialect dependencies required by the implementation.

## Dependencies
The target links `MLIRArithAttrToLLVMConversion`, `MLIRLLVMCommonConversion`, `MLIRLLVMDialect`, `MLIRMathDialect`, `MLIRPass`, and `MLIRTransforms`. These cover fast-math/constrained-FP attribute conversion, vector-aware LLVM lowering patterns, target LLVM ops, source Math ops, pass infrastructure, and dialect conversion.

## Integration points
Downstream convert-to-LLVM pipelines link this target for both the pass and the dialect conversion interface registered by the implementation.

## Risks
The target must include attribute conversion support because many patterns preserve fast-math or constrained floating-point metadata. Omitting `MLIRLLVMCommonConversion` would break core pattern base classes and type conversion.

## Test/build signals
Build success validates availability of generated pass declarations and LLVM conversion infrastructure. Runtime tests should verify the library can be loaded into a tool that registers the Math-to-LLVM pass and convert-to-LLVM interface.

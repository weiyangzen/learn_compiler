# Research: sources/llvm-project/mlir/lib/Dialect/Func/TransformOps/CMakeLists.txt

## Purpose
This CMake file defines the Func Transform dialect extension library.

## Important APIs/data structures
The target is `MLIRFuncTransformOps`, compiled from `FuncTransformOps.cpp` and generated dependency `MLIRFuncTransformOpsIncGen`.

## Control flow
CMake declares the transform op implementation, public header directory, generated dependency, and link libraries used by Func transform ops.

## Dependencies
The target links `MLIRFuncDialect`, `MLIRFuncToLLVM`, `MLIRIR`, `MLIRLLVMCommonConversion`, `MLIRLLVMDialect`, `MLIRTransformDialect`, and `MLIRFuncUtils`.

## Integration points
Transform dialect scripts that manipulate Func operations or apply Func-to-LLVM patterns require this library and its registry extension.

## Risks
The target crosses Func, LLVM conversion, and Transform dialect libraries; dependency drift can create link failures. Generated transform op declarations must be built before this source.

## Test/build signals
Successful build validates generated transform op integration. Transform dialect tests for Func-to-LLVM pattern application, cast-and-call insertion, and signature replacement exercise the target.

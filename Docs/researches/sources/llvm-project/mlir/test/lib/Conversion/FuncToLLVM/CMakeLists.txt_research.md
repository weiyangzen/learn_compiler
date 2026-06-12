# Research: sources/llvm-project/mlir/test/lib/Conversion/FuncToLLVM/CMakeLists.txt

## Purpose

Builds the Func-to-LLVM conversion test support library.

## Important APIs and Data Structures

Defines `MLIRTestFuncToLLVM` with `TestConvertCallOp.cpp` and `TestConvertFuncOp.cpp`, links `MLIRTestDialect`, FuncToLLVM, LLVM common conversion, LLVM dialect, LLVM IR transforms, and pass libraries.

## Control Flow

CMake compiles the listed conversion test passes, links conversion dependencies, and adds private include directories for generated test dialect headers.

## Dependencies

Depends on MLIR conversion libraries, LLVM dialect, pass infrastructure, test dialect target, and CMake helper macros.

## Integration Points

Included under `mlir/test/lib/Conversion`; provides test-only conversion passes used by `mlir-opt` regression tests.

## Risks

Generated test dialect include paths are required; wrong paths or missing links break compilation. Source list drift can omit pass registrations.

## Test and Build Signals

Build signal is successful `MLIRTestFuncToLLVM` target linkage.

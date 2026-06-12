# Research: sources/llvm-project/mlir/lib/Conversion/AsyncToLLVM/CMakeLists.txt

## Purpose
Defines the `MLIRAsyncToLLVM` conversion library that builds the Async-to-LLVM lowering implementation from `AsyncToLLVM.cpp`.

## Important APIs/data structures
The main CMake API is `add_mlir_conversion_library`. The library exposes headers under `mlir/Conversion/AsyncToLLVM` and depends on generated conversion pass declarations through `MLIRConversionPassIncGen`.

## Control Flow
CMake registers a single source file, adds the public header directory, wires generated pass dependencies, links the LLVM `Core` component, and publishes MLIR dialect/conversion libraries needed by the implementation.

## Dependencies
Links `MLIRArithDialect`, `MLIRAsyncDialect`, `MLIRFuncToLLVM`, `MLIRFuncTransforms`, `MLIRLLVMCommonConversion`, `MLIRLLVMDialect`, and `MLIRTransforms`.

## Integration Points
The target is included by the parent conversion CMake tree and is consumed by MLIR tools or aggregate libraries that need async lowering into the LLVM dialect and runtime ABI.

## Risks
Missing `MLIRFuncToLLVM` or `MLIRLLVMCommonConversion` would surface as unresolved pattern/type conversion symbols. Dropping `MLIRConversionPassIncGen` would break generated pass base inclusion.

## Test/build signals
A successful build of `MLIRAsyncToLLVM` validates target wiring. Runtime behavior is covered by MLIR conversion tests that load the pass and check emitted runtime declarations and LLVM coroutine operations.

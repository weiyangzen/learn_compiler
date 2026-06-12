# Research: sources/llvm-project/mlir/lib/Conversion/LinalgToStandard/CMakeLists.txt

## Purpose
This CMake file builds the Linalg-to-Standard conversion library.

## Important APIs/data structures
It defines `MLIRLinalgToStandard` from `LinalgToStandard.cpp`, adds the public conversion include directory, and depends on generated conversion pass declarations.

## Control Flow
CMake compiles the conversion implementation and links it with the dialect and transform libraries needed to lower Linalg operations toward standard/control-flow/memref/function-level IR.

## Dependencies
Dependencies include LLVM `Core` plus `MLIRFuncDialect`, `MLIRIR`, `MLIRLinalgDialect`, `MLIRLinalgTransforms`, `MLIRLLVMDialect`, `MLIRMemRefDialect`, `MLIRPass`, `MLIRSCFDialect`, and `MLIRTransforms`.

## Integration Points
The library makes the Linalg-to-Standard conversion pass and helpers available to MLIR conversion pipelines that progressively lower structured ops before LLVM or target-specific lowering.

## Risks
This build file references `LinalgToStandard.cpp`, which is outside the requested research set, so behavior details are inferred only from build linkage. Link dependency churn can affect downstream conversion tools.

## Test/build signals
Build success validates library composition. Behavioral tests should run the Linalg-to-Standard conversion pass and confirm generated func/memref/SCF/LLVM-related IR remains legal for subsequent pipelines.

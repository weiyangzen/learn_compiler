# Research: sources/llvm-project/mlir/include/mlir/Dialect/OpenMP/Transforms/Passes.td

## Purpose
Declares OpenMP transform passes for MLIR's pass generation infrastructure.

## Important APIs/Data Structures
Defines `MarkDeclareTargetPass` on `ModuleOp`, `PrepareForOMPOffloadPrivatizationPass` on `ModuleOp`, and `StackToSharedPass` on `mlir::LLVM::LLVMFuncOp`. Each pass has a command-line pipeline name, summary, description, and dependent dialect list.

## Control Flow
The file is declarative. MLIR TableGen consumes the pass records and emits pass base classes, factory declarations, registration code, C API declarations, and documentation.

## Dependencies
Includes `mlir/Pass/PassBase.td`. The passes depend on OpenMP and LLVM dialects as declared: `MarkDeclareTargetPass` requires `mlir::omp::OpenMPDialect`, offload privatization requires `LLVM::LLVMDialect`, and stack-to-shared requires OpenMP.

## Integration Points
These pass definitions become public APIs via `Passes.h` and build products from `Transforms/CMakeLists.txt`. They integrate with OpenMP offload preparation, declare-target propagation, and target-device stack allocation rewriting.

## Risks
Pass anchor operation names are part of generated API and pipeline behavior. Missing dependent dialects can cause pass pipelines to fail when creating operations. Descriptions mention detailed semantics that should remain aligned with implementations.

## Test/Build Signals
Successful generation of pass declarations and docs verifies syntax. Pipeline tests should cover `omp-mark-declare-target`, `omp-offload-privatization-prepare`, and `omp-stack-to-shared`, including dialect loading and expected IR rewrites.

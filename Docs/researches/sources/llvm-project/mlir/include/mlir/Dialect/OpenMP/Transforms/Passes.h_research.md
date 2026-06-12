# Research: sources/llvm-project/mlir/include/mlir/Dialect/OpenMP/Transforms/Passes.h

## Purpose
Public C++ header for constructing and registering OpenMP transform passes.

## Important APIs/Data Structures
The header forward-declares `mlir::LLVM::LLVMFuncOp`, opens `mlir::omp`, and expands generated pass declarations and registration functions with `GEN_PASS_DECL` and `GEN_PASS_REGISTRATION` before including `Passes.h.inc`.

## Control Flow
There is no runtime logic in this wrapper. Its compile-time control flow selects which generated pass APIs are emitted by setting macros before including the generated file.

## Dependencies
Depends on `mlir/Pass/Pass.h` and the generated `mlir/Dialect/OpenMP/Transforms/Passes.h.inc`, produced from `Passes.td`.

## Integration Points
Pass pipelines and tools include this header to call generated pass factories and registration routines for OpenMP-specific transformations. It also gives implementation files a stable namespace for pass declarations.

## Risks
The generated include must match the pass definitions and CMake target. If pass names or operation anchors in `Passes.td` change, users of generated factory names may need updates.

## Test/Build Signals
Compilation of OpenMP transform libraries and tools that register all OpenMP passes is the main signal. Pipeline parsing tests for OpenMP pass names confirm the generated registration APIs work.

# Research: sources/llvm-project/mlir/lib/Dialect/LLVMIR/Transforms/CMakeLists.txt

## Purpose
This CMake file defines the `MLIRLLVMIRTransforms` dialect library. It collects LLVMIR transform implementation files into one build target and declares their generated pass and link dependencies.

## Important APIs/data structures
The only build API used is `add_mlir_dialect_library(MLIRLLVMIRTransforms ...)`. The source list includes comdat insertion, debug-info expression rewriting/legalization, debug scope creation, inliner interface registration, export legalization, NVVM optimization, C wrapper requests, and visibility rewriting.

## Control Flow
At configure/generate time, CMake creates the library target, adds a dependency on `MLIRLLVMPassIncGen`, and links the public MLIR libraries required by these transforms. There is no runtime control flow in this file.

## Dependencies
The target links `MLIRIR`, `MLIRFuncDialect`, `MLIRLLVMDialect`, `MLIRPass`, `MLIRTransforms`, `MLIRNVVMDialect`, and `MLIROpenMPDialect`. The generated pass include dependency must be available before compiling transform sources that include `Passes.h.inc`.

## Integration Points
Any tool or library that needs LLVMIR transform passes or inliner interfaces links this target. The source list here is the authoritative build inclusion point for the transform files in this directory.

## Risks
Forgetting to update this file when adding a new transform implementation causes missing symbols or unregistered passes. Over-linking increases dependencies for consumers, while under-linking can fail only at link time. Source order is not semantically important but missing generated dependencies can cause parallel build races.

## Test/build signals
The primary signal is successful CMake generation and build of `MLIRLLVMIRTransforms`. Link tests for tools that use LLVMIR passes can catch missing libraries. Adding or removing transform files should be accompanied by build checks from a clean tree.

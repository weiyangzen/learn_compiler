# Research: sources/llvm-project/mlir/lib/Dialect/LLVMIR/Transforms/UseDefaultVisibilityPass.cpp

## Purpose
This file implements a pass that rewrites default LLVM symbol visibility to a configured non-default visibility. It is useful when a target or pipeline wants formerly default-visible LLVM functions and globals to become hidden or otherwise restricted.

## Important APIs/data structures
The pass class is `UseDefaultVisibilityPass`, generated from `LLVMUseDefaultVisibilityPassBase`. It reads the `useVisibility` pass option and visits `LLVM::LLVMFuncOp`, `LLVM::GlobalOp`, `LLVM::IFuncOp`, and `LLVM::AliasOp`.

## Control Flow
If the requested visibility is `Default`, the pass exits without changes. Otherwise it walks all nested operations. For each supported LLVM symbol-like operation, it checks `getVisibility_()` and only rewrites entries that are currently `Default`, preserving explicitly non-default visibility.

## Dependencies
The file depends on LLVM dialect attributes and operations, generated pass infrastructure, MLIR pass support, and LLVM `TypeSwitch`.

## Integration Points
The pass operates on LLVM dialect IR before export or linking. It affects symbol visibility consumed by LLVM IR translation and object emission.

## Risks
The pass intentionally skips symbols already marked with non-default visibility, so it cannot be used to force all symbols to one visibility. It covers only four LLVM op classes; new symbol-bearing LLVM dialect ops need explicit inclusion. The unusual accessor names `getVisibility_` and `setVisibility_` reflect generated operation APIs and must match TableGen output.

## Test/build signals
Tests should cover functions, globals, ifuncs, aliases, existing hidden/protected visibility, and the no-op default option. Build coverage is part of `MLIRLLVMIRTransforms`.

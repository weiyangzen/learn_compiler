# Research: sources/llvm-project/mlir/lib/CAPI/IR/Pass.cpp

## Purpose
This file implements the general C API for MLIR pass management and externally defined passes. It exposes pass manager creation, nesting, pipeline parsing/printing, IR printing, verifier/timing/statistics controls, pass insertion, running passes, and a C-callback-backed `ExternalPass`.

## Important APIs/data structures
The primary C handles are `MlirPassManager`, `MlirOpPassManager`, `MlirPass`, `MlirExternalPass`, `MlirOperation`, `MlirDialectHandle`, and `MlirExternalPassCallbacks`. The implementation wraps `mlir::PassManager`, `mlir::OpPassManager`, `mlir::Pass`, `mlir::DialectRegistry`, and `mlir::RegisteredOperationName`.

## Control Flow
Pass manager APIs allocate, configure, and destroy C++ managers. Running unwraps the manager and operation and returns an `MlirLogicalResult`. Pipeline APIs parse text into an existing manager or print textual pipelines through callback streams. Pass ownership is transferred by wrapping raw pass pointers in `std::unique_ptr<Pass>` when added. `ExternalPass` stores callback metadata, calls optional construct/destruct/initialize/clone callbacks, registers dependent dialects via dialect handles, filters schedulability by optional op name, and delegates `runOnOperation` to the C callback.

## Dependencies
The file includes `mlir-c/Pass.h`, C API wrappers for IR, pass, support, and utilities, `mlir/Pass/PassManager.h`, and LLVM error-handling support. It relies on the core pass library linked by `MLIRCAPIIR`.

## Integration Points
This is the C API bridge for `mlir-opt`-style pass pipelines in embedders and language bindings. It integrates with `DialectHandle.cpp` for dependent dialect loading, `IR.cpp` for operations/contexts, and transform-generated C APIs that create concrete passes.

## Risks
External pass callbacks must supply valid `run` and `clone` behavior; pass managers may clone passes during execution, so user data lifetime must be robust. `mlirPassManagerEnableIRPrinting` writes to `llvm::errs()` unless a file-tree path is provided. Ownership transfers mean a pass handle must not be reused after adding it to a manager. The optional op-name anchor is represented by non-empty string length only.

## Test/build signals
Build coverage is through `MLIRCAPIIR`. Useful tests parse and print pipelines, add generated and external passes, verify clone/destruct callbacks, run on compatible and incompatible operations, enable verifier/timing/statistics, and check dependent dialect registration.

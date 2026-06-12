# Research: sources/llvm-project/mlir/include/mlir/Dialect/IRDL/IRDLLoading.h

## Purpose

`IRDLLoading.h` declares the public entry point for loading dialects described by IRDL operations from an MLIR module. It is the small C++ API boundary between parsed IRDL definitions and runtime registration of dynamic MLIR objects.

## Important APIs and Data Structures

- `mlir::irdl::loadDialects(ModuleOp op)` loads all dialect definitions found in a module.
- The API returns `llvm::LogicalResult`, indicating success or verifier/loading failure.
- The file forward-declares `mlir::ModuleOp` and `llvm::LogicalResult` to keep the header lightweight.

## Control Flow

Callers pass a module containing `irdl.dialect` definitions. The implementation, outside this header, is expected to walk those definitions, create dynamic dialect/type/attribute/operation definitions, and install generated verifiers. Failure should propagate through the returned `LogicalResult`.

## Dependencies

This header intentionally avoids including full MLIR operation definitions. It depends conceptually on IRDL op definitions, dynamic dialect support, and verifier construction, but exposes only forward declarations.

## Integration Points

The function is the integration point for tools or tests that parse IRDL modules and want to make the described dialects available in an MLIR context. It works alongside IRDL symbol lookup and verifier creation APIs declared in sibling headers.

## Risks

Because loading changes runtime dialect availability, callers need to ensure the input module has already passed IRDL structural verification. Runtime-loaded dialects cannot support constraints that require compiled C++ predicates, such as `irdl.c_pred`.

## Test and Build Signals

Build signals include successful inclusion without pulling heavy IRDL implementation headers. Test signals include loading valid modules with multiple dialects, failure on malformed definitions, correct registration of dynamic types/attributes/ops, and stable behavior when symbols or constraints are unresolved.

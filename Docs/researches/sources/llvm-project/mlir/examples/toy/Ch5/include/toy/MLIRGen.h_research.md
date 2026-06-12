# Research: sources/llvm-project/mlir/examples/toy/Ch5/include/toy/MLIRGen.h

## Purpose
Declares the public entry point for lowering a Toy AST module to an MLIR module.

## Important APIs/data structures
The key API is `toy::mlirGen(mlir::MLIRContext &, ModuleAST &) -> mlir::OwningOpRef<mlir::ModuleOp>`. The header forward-declares `MLIRContext`, `OwningOpRef`, `ModuleOp`, and `ModuleAST`.

## Control flow
This header has no runtime control flow. The implementation in `mlir/MLIRGen.cpp` performs AST traversal and operation creation.

## Dependencies
Only includes `<memory>` and relies on forward declarations to keep compile-time dependencies low.

## Integration points
Included by `toyc.cpp` to build MLIR from parsed Toy source. The implementation depends on Toy AST and dialect details.

## Risks
The API returns null on generation or verification failure, so callers must check it. Because `ModuleAST` is mutable, the interface does not promise read-only generation.

## Test/build signals
Compilation of `toyc-ch5` validates the declaration/definition match. Runtime signal is successful `toyc-ch5 -emit=mlir` from Toy input.

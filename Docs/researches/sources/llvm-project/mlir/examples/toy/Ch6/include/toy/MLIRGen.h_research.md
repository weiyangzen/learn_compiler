# Research: sources/llvm-project/mlir/examples/toy/Ch6/include/toy/MLIRGen.h

## Purpose
Declares the Chapter 6 public API for generating MLIR from a Toy AST module.

## Important APIs/data structures
The key declaration is `toy::mlirGen(mlir::MLIRContext &, ModuleAST &) -> mlir::OwningOpRef<mlir::ModuleOp>`.

## Control flow
No runtime control flow is present in the header; `mlir/MLIRGen.cpp` implements traversal and op emission.

## Dependencies
Uses forward declarations for MLIR context/module ownership and Toy `ModuleAST`, keeping the header lightweight.

## Integration points
Included by the Chapter 6 compiler driver for Toy input compilation.

## Risks
Callers must handle a null return when generation or verification fails. The non-const AST reference leaves mutation possible.

## Test/build signals
Successful `toyc-ch6 -emit=mlir` from Toy source validates the declaration/implementation path.

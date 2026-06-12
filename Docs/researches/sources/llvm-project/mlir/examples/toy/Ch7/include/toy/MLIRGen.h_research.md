# Research: sources/llvm-project/mlir/examples/toy/Ch7/include/toy/MLIRGen.h

## Purpose
Declares the public entry point for generating MLIR from a chapter 7 Toy `ModuleAST`.

## Important APIs/Data Structures
Forward-declares `mlir::MLIRContext`, `mlir::OwningOpRef`, `mlir::ModuleOp`, and `toy::ModuleAST`. Declares `toy::mlirGen(MLIRContext &, ModuleAST &)`.

## Control Flow
No implementation flow exists in the header. The implementation in `mlir/MLIRGen.cpp` returns a populated `ModuleOp` or null on failure.

## Dependencies
Uses minimal forward declarations plus `<memory>` to keep include dependencies small.

## Integration Points
Included by `toyc.cpp`, which calls `mlirGen` after parsing Toy source. It shields the driver from AST-to-MLIR implementation details.

## Risks
Any signature change must be reflected in the driver and implementation. The header does not expose diagnostics behavior; callers must infer failure from a null owning reference.

## Test/Build Signals
Compile linkage validates the declaration/definition match. Functional signals are `toyc-ch7 -emit=mlir` on Toy source, including struct examples.

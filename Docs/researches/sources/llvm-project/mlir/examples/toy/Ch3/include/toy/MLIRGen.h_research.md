# Research: sources/llvm-project/mlir/examples/toy/Ch3/include/toy/MLIRGen.h

## Purpose
Declares the public MLIR generation entry point for Ch3. It separates the Toy AST front end from the implementation that lowers the AST into an MLIR `ModuleOp` containing Toy dialect operations.

## Important APIs/Data Structures
- Forward declares `mlir::MLIRContext`, `mlir::OwningOpRef`, and `mlir::ModuleOp` to keep the header lightweight.
- Forward declares `toy::ModuleAST` as the input structure.
- Declares `toy::mlirGen(mlir::MLIRContext &, ModuleAST &)`, returning `mlir::OwningOpRef<mlir::ModuleOp>` or null on failure.

## Control Flow
The header has no runtime control flow; callers create/load an MLIR context, parse a Toy module, and pass the AST to the implementation in `mlir/MLIRGen.cpp`.

## Dependencies
Only includes `<memory>` and relies on forward declarations for MLIR classes. The implementation supplies dependencies on Toy AST, Toy dialect operations, builders, verifier, and LLVM support types.

## Integration Points
`toyc.cpp` calls this API when `-emit=mlir` is requested for Toy input. The returned module is then dumped directly or passed through optimization/analysis passes depending on the chapter.

## Risks
Callers must load/register the Toy dialect in the `MLIRContext` before or while generating/printing operations. A null result indicates codegen or verification failure and must be checked before dereferencing.

## Test/Build Signals
Build signal is successful linking against `mlir/MLIRGen.cpp` and MLIR IR libraries. Runtime signal is `toyc-ch3 -emit=mlir input.toy` returning a valid `module` containing `toy.func` operations.

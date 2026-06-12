# Research: sources/llvm-project/mlir/examples/toy/Ch6/mlir/MLIRGen.cpp

## Purpose
Translates the chapter 6 Toy AST into high-level Toy dialect MLIR. It preserves language structure as Toy operations so later canonicalization, shape inference, inlining, affine lowering, and LLVM lowering can operate on semantic IR.

## Important APIs/Data Structures
`MLIRGenImpl` owns a `ModuleOp`, `OpBuilder`, and scoped symbol table mapping variable names to `mlir::Value`. It emits `toy::FuncOp`, `ReturnOp`, `AddOp`, `MulOp`, `ConstantOp`, `TransposeOp`, `GenericCallOp`, `PrintOp`, and `ReshapeOp`. Public entry point is `toy::mlirGen(MLIRContext &, ModuleAST &)`.

## Control Flow
The generator creates a module, emits each AST function, verifies the module, and returns an owning module reference. Function emission creates a scoped symbol table, builds a Toy function with unranked tensor arguments, binds entry block arguments, emits body expressions, and patches the function result type if a return value exists. Expression emission recursively lowers AST nodes to Toy ops.

## Dependencies
Depends on Toy AST, Toy dialect op builders/verifiers, MLIR builders, builtin types, verifier, LLVM RTTI, `ScopedHashTable`, and source locations from the lexer.

## Integration Points
Called by `toyc.cpp` when compiling `.toy` input. Its output feeds all Toy optimization and lowering passes.

## Risks
Function call result type is initially generic and shape inference must resolve later. Unknown variables and invalid builtins emit MLIR errors. The print branch accidentally returns success on failed print codegen, which can mask an error path.

## Test/Build Signals
Primary signals are `-emit=mlir` output, MLIR verifier failures after generation, and parser/codegen tutorial tests that exercise variables, literals, returns, calls, transpose, print, and reshapes.

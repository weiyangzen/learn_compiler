# Research: sources/llvm-project/mlir/examples/toy/Ch4/mlir/MLIRGen.cpp

## Purpose
Converts the Toy AST into an MLIR `ModuleOp` using the Toy dialect. It preserves high-level Toy semantics while producing verifiable MLIR for optimization, shape inference, and later chapter lowering.

## Important APIs/data structures
The main implementation is `MLIRGenImpl`, exposed through `toy::mlirGen(MLIRContext &, ModuleAST &)`. It owns an `OpBuilder`, a `ModuleOp`, and a scoped symbol table mapping Toy variable names to MLIR `Value`s. It emits `toy.func`, `toy.constant`, `toy.add`, `toy.mul`, `toy.reshape`, `toy.generic_call`, `toy.transpose`, `toy.print`, and `toy.return`.

## Control flow
Module generation creates an empty module, emits each function, and verifies the result. Function generation creates a scoped symbol table, declares block arguments, emits the body, inserts an implicit void return if needed, and marks non-`main` functions private. Expression generation dispatches by AST kind, recursively emits operands, and creates the matching Toy op.

## Dependencies
Depends on Toy AST/Lexer/Dialect headers, MLIR builders, builtin ops/types, verifier, diagnostics, and LLVM scoped hash tables and RTTI helpers.

## Integration points
Called by `toyc.cpp` after parsing Toy source. Its output is consumed by the pass manager, shape inference, inlining, canonicalization, and optional lowering paths.

## Risks
Only `+` and `*` are supported despite parser precedence recognizing `-`. `PrintExprAST` failure returns success in one branch, which can mask print-generation errors. Variable redeclaration failure returns null without a diagnostic at the declaration site.

## Test/build signals
`toyc-ch4 -emit=mlir` should verify generated modules. Tests should exercise literals, reshapes from declared shapes, duplicate variable declarations, unknown variables, function calls, `transpose`, print, and return-bearing functions.

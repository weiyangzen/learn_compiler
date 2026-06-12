# Research: sources/llvm-project/mlir/examples/toy/Ch2/mlir/MLIRGen.cpp

## Purpose
Implements lowering from the Toy AST into MLIR using the Toy dialect for Ch2. It preserves high-level Toy semantics as custom MLIR operations and verifies the resulting module.

## Important APIs/Data Structures
- Public API: `toy::mlirGen(mlir::MLIRContext &, ModuleAST &)`, returning `OwningOpRef<ModuleOp>`.
- Internal `MLIRGenImpl` owns an `OpBuilder`, current `ModuleOp`, and scoped symbol table from variable names to MLIR values.
- Converts AST locations to `FileLineColLoc`.
- Emits `toy.func`, `toy.constant`, `toy.add`, `toy.mul`, `toy.reshape`, `toy.transpose`, `toy.generic_call`, `toy.print`, and `toy.return` operations.
- Uses `getType()` helpers to map Toy shapes to ranked or unranked `f64` tensor types.

## Control Flow
Module generation creates an empty MLIR module, lowers each `FunctionAST`, and verifies the module. Function generation creates a scoped symbol table, builds a `FuncOp`, binds block arguments, emits body expressions in order, and inserts an implicit void return if needed. Expression generation dispatches by AST kind, recursively emits operands before enclosing operations, and reports MLIR diagnostics on unknown variables or invalid operators.

## Dependencies
Depends on Toy AST, lexer locations, Toy dialect operation classes, MLIR builders, builtin ops/types, verifier, diagnostics, blocks/values, and LLVM scoped hash table and casting utilities.

## Integration Points
Called by the chapter `toyc.cpp` driver for Toy input when `-emit=mlir` is selected. The generated Toy dialect IR is consumed by MLIR verification, optional Ch3/Ch4 canonicalization and shape inference passes, and textual MLIR printing/parsing.

## Risks
Semantic analysis is minimal: calls are emitted as generic calls without callee signature checking, and variable redeclarations fail codegen rather than parse. Binary lowering only supports `+` and `*` despite parser precedence including `-`, so `-` reaches an invalid-operator diagnostic. Print generation currently returns success even if nested print argument generation fails in one path, which can mask a block-level failure.

## Test/Build Signals
Runtime signal is `toyc-ch2 -emit=mlir input.toy` producing verifier-clean Toy MLIR. Negative tests should cover unknown variables, invalid operators, malformed return types, duplicate declarations, tensor literal shapes, and builtin `transpose` arity.

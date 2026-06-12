# Research: sources/llvm-project/mlir/examples/toy/Ch7/mlir/MLIRGen.cpp

## Purpose
Generates high-level Toy dialect MLIR from the chapter 7 AST, including named struct types, struct literals, and struct member access.

## Important APIs/Data Structures
`MLIRGenImpl` owns `ModuleOp`, `OpBuilder`, a scoped symbol table mapping variable names to `(Value, VarDeclExprAST *)`, `functionMap`, and `structMap`. It emits tensor ops, function/call/return ops, `StructConstantOp`, and `StructAccessOp`.

## Control Flow
Module generation iterates top-level records in source order, generating functions and structs. Struct generation converts fields to MLIR element types and records them by name. Function generation creates entry scopes and emits bodies. Binary `.` is handled before RHS codegen by resolving a member index from AST struct metadata; other binary ops emit add/mul. Struct literals recursively build `ArrayAttr` plus `StructType`.

## Dependencies
Depends on Toy AST/dialect/lexer, MLIR builders, verifier, attributes/types, LLVM `StringMap`, scoped hash tables, RTTI, and error handling.

## Integration Points
Called by `toyc.cpp` for Toy source input. Its generated module is the input to canonicalization, inlining, shape inference, lowerings, and MLIR dumps.

## Risks
Top-level source order matters: `functionMap` only contains functions already generated, so calls to later-defined functions fail. `structMap` also requires referenced struct types to have been generated. `getConstantAttr(LiteralExprAST)` uses unranked type for struct literal tensor elements in one branch, which can affect exact type matching against named struct declarations.

## Test/Build Signals
Signals include MLIR verifier failures, errors for unknown struct/function/member names, and `-emit=mlir` output for struct definitions, literals, field access, and typed declarations.

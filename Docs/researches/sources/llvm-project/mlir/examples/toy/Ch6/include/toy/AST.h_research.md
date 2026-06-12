# Research: sources/llvm-project/mlir/examples/toy/Ch6/include/toy/AST.h

## Purpose
Defines the Chapter 6 Toy AST node hierarchy. This file is byte-identical to the listed Chapter 5 `AST.h`.

## Important APIs/data structures
Important structures/classes are `VarType`, `ExprAST`, `ExprASTList`, expression subclasses for numbers, literals, variables, declarations, returns, binary ops, calls, and prints, plus `PrototypeAST`, `FunctionAST`, `ModuleAST`, and `dump(ModuleAST &)`.

## Control flow
The header mainly provides constructors, accessors, ownership layout, and LLVM-style RTTI hooks. Parsing builds these nodes; later stages traverse them.

## Dependencies
Depends on Toy `Lexer.h` for `Location`, LLVM `ArrayRef`/`StringRef`/casting, STL `unique_ptr`, vectors, utility, and optional.

## Integration points
Used by the Chapter 6 parser, AST dumper, MLIR generator, and compiler driver.

## Risks
The AST does not encode semantic validation, so unresolved identifiers and type issues are deferred. Accessors expose mutable/raw views into owned children.

## Test/build signals
`toyc-ch6 -emit=ast` and `-emit=mlir` should validate that parser output and MLIR generation still agree with this structure.

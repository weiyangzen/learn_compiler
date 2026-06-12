# Research: sources/llvm-project/mlir/examples/toy/Ch5/include/toy/AST.h

## Purpose
Defines the in-memory AST for Chapter 5 Toy source. The AST is simple, ownership-oriented, and designed as parser output plus MLIR generation input.

## Important APIs/data structures
Important structures/classes are `VarType`, base `ExprAST`, `ExprASTList`, `NumberExprAST`, `LiteralExprAST`, `VariableExprAST`, `VarDeclExprAST`, `ReturnExprAST`, `BinaryExprAST`, `CallExprAST`, `PrintExprAST`, `PrototypeAST`, `FunctionAST`, and `ModuleAST`. `toy::dump(ModuleAST &)` is declared for diagnostic dumping.

## Control flow
There is no active algorithm beyond constructors/accessors and LLVM-style `classof` RTTI hooks. Ownership flows through `std::unique_ptr`; modules own functions by value, functions own prototypes and body lists, and expressions own child expressions.

## Dependencies
Depends on Toy `Location` from `Lexer.h`, LLVM `ArrayRef`, `StringRef`, casting support, STL vectors, optional return expressions, and `std::unique_ptr`.

## Integration points
Produced by `Parser.h`, dumped by `parser/AST.cpp`, and consumed by `MLIRGen.cpp`. Source locations are preserved for MLIR diagnostics.

## Risks
Accessors are mostly non-const and expose raw pointers or references into owned storage. `ReturnExprAST` stores an `optional<unique_ptr<ExprAST>>`, which requires careful move semantics. The tree performs no semantic validation.

## Test/build signals
Parser and MLIRGen builds validate the public surface. Runtime signals are `toyc-ch5 -emit=ast` and `toyc-ch5 -emit=mlir` on declarations, literals, calls, prints, and optional returns.

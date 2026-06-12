# Research: sources/llvm-project/mlir/examples/toy/Ch1/include/toy/AST.h

## Purpose
Defines the chapter 1 Toy language abstract syntax tree in simple C++ classes.

## Important APIs/Data Structures
`VarType`, base `ExprAST`, `ExprASTList`, expression nodes `NumberExprAST`, `LiteralExprAST`, `VariableExprAST`, `VarDeclExprAST`, `ReturnExprAST`, `BinaryExprAST`, `CallExprAST`, `PrintExprAST`, plus `PrototypeAST`, `FunctionAST`, `ModuleAST`, and `dump(ModuleAST &)`.

## Control Flow
The parser constructs ownership trees using `std::unique_ptr`. Each node records a `Location` and kind for LLVM-style RTTI via `classof`. Function and module containers expose accessors/iterators for later dumping or lowering.

## Dependencies
Depends on `toy/Lexer.h`, LLVM `ArrayRef`, `StringRef`, casting support, and C++ `vector`, `utility`, and `optional`.

## Integration Points
Used by Toy chapter 1 parser/compiler code as the in-memory representation before any MLIR generation.

## Risks
The AST is optimized for tutorial simplicity, not memory/layout efficiency. Many getters return non-const pointers or ArrayRefs to `unique_ptr`, so callers must respect ownership.

## Test/Build Signals
Build signal is successful compilation of `toyc-ch1`; runtime signal is AST dump output matching parsed Toy input.

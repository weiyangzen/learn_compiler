# Research: sources/llvm-project/mlir/examples/toy/Ch7/include/toy/AST.h

## Purpose
Defines the chapter 7 Toy AST, including the struct extensions added after earlier tutorial chapters. The AST is the parser output and MLIRGen input.

## Important APIs/Data Structures
Core types include `Location`, `VarType`, `ExprAST`, `ExprASTList`, expression subclasses, `PrototypeAST`, `RecordAST`, `FunctionAST`, `StructAST`, and `ModuleAST`. New Ch7 pieces include `StructLiteralExprAST`, named `VarType::name`, `RecordAST`, and top-level `StructAST`.

## Control Flow
This header has no algorithmic control flow beyond constructors and accessors. Ownership is tree-shaped using `std::unique_ptr`; `ModuleAST` iterates over top-level records, which can be functions or structs.

## Dependencies
Depends on `toy/Lexer.h`, LLVM `ArrayRef`, `StringRef`, RTTI support, STL vectors, optional, and unique pointers.

## Integration Points
Used by `Parser.h` to construct nodes, `parser/AST.cpp` to dump nodes, and `mlir/MLIRGen.cpp` to produce Toy dialect IR. `dump(ModuleAST &)` is declared for the driver.

## Risks
The AST carries limited semantic validation; type names and struct member correctness are resolved in MLIRGen. Accessors often return mutable pointers/references, so callers must respect unique ownership lifetimes.

## Test/Build Signals
Build failures expose API drift across parser, dumper, and MLIRGen. AST dump tests with struct definitions, struct literals, named typed declarations, and field access cover the Ch7 additions.

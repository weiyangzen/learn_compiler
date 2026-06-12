# Research: sources/llvm-project/mlir/examples/toy/Ch6/parser/AST.cpp

## Purpose
Implements the chapter 6 AST dumper for Toy source programs. It is a debug and tutorial visibility tool used by `toyc -emit=ast`.

## Important APIs/Data Structures
The central class is `ASTDumper`, backed by an `Indent` RAII helper and a `loc` formatting helper. It handles `ModuleAST`, `FunctionAST`, `PrototypeAST`, `ExprASTList`, `VarDeclExprAST`, numbers, literals, variables, returns, binary operations, calls, and print expressions.

## Control Flow
`toy::dump(ModuleAST &)` creates an `ASTDumper` and begins at the module. The dumper recursively dispatches expression nodes with `llvm::TypeSwitch`, prints indentation-sensitive blocks, and uses `printLitHelper` to recursively render tensor literal dimensions and elements.

## Dependencies
Depends on `toy/AST.h`, LLVM `TypeSwitch`, `dyn_cast`/`cast`, `interleaveComma`, `Twine`, and `raw_ostream`. Output is written to `llvm::errs()`.

## Integration Points
Called only by the compiler driver’s `dumpAST()` path. It reflects AST node structure from the parser and is independent of MLIR generation.

## Risks
The default expression branch prints unknown kinds, so newly added AST node kinds can appear as generic unknown output until this file is updated. `VarDeclExprAST` dumping directly dumps the initializer and assumes it exists in chapter 6 declarations.

## Test/Build Signals
Useful signals are `toyc-ch6 -emit=ast` golden output and compile errors if AST APIs change. Parser tests using nested literals and return/print/call nodes exercise most branches.

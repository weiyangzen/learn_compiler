# Research: sources/llvm-project/mlir/examples/toy/Ch4/parser/AST.cpp

## Purpose
Implements the Toy AST dumper used by `-emit=ast`. It traverses parser-created AST nodes and prints a structured, indented representation to `llvm::errs()`.

## Important APIs/data structures
The central helper is `ASTDumper`, with overloads for `ModuleAST`, `FunctionAST`, `PrototypeAST`, `ExprASTList`, and each expression subclass. `Indent` is an RAII helper for indentation, and `loc()` formats `Location` as file/line/column text.

## Control flow
`toy::dump(ModuleAST &)` constructs an `ASTDumper` and starts at the module. Expression dispatch uses `llvm::TypeSwitch`; each node printer emits a line and recursively prints child nodes. Literal dumping recursively prints nested tensor dimensions and scalar elements.

## Dependencies
Depends on `toy/AST.h`, LLVM `TypeSwitch`, casting utilities, `interleaveComma`, `Twine`, and raw streams.

## Integration points
Called from `toyc.cpp` when `-emit=ast` is selected for Toy input. The output format reflects the AST classes in the chapter headers and parser.

## Risks
Output is diagnostic text rather than a stable serialization format. Unknown expression kinds fall back to a generic message, so newly added AST nodes require dumper updates for useful output. It prints to stderr, not stdout.

## Test/build signals
`toyc-ch4 -emit=ast` should show modules, functions, prototypes, blocks, declarations, literals, calls, prints, binary ops, and returns with source locations.

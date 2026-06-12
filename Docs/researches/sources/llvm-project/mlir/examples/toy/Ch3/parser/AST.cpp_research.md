# Research: sources/llvm-project/mlir/examples/toy/Ch3/parser/AST.cpp

## Purpose
Implements the Toy AST dumper used by the chapter driver to print a parsed Toy module in a structured textual form. It is a debugging and tutorial aid for validating parser output before later compiler stages consume the AST.

## Important APIs/Data Structures
- Public entry point: `toy::dump(ModuleAST &)`, which instantiates `ASTDumper`.
- `ASTDumper` has overloads for `ModuleAST`, `FunctionAST`, `PrototypeAST`, `ExprASTList`, declarations, returns, numbers, literals, variables, binary expressions, calls, and builtin print expressions.
- `Indent` is an RAII helper that maintains indentation during recursive traversal.
- The `loc()` helper formats AST node source locations as `@file:line:col`.
- `printLitHelper()` recursively prints nested tensor literals with their inferred dimensions.

## Control Flow
`dump(ModuleAST *)` prints the module header and walks each function. Function dumping prints the prototype and body block; block dumping walks each expression in sequence. Expression dumping uses `llvm::TypeSwitch` to dispatch from the base `ExprAST` pointer to concrete node dump methods, each of which prints local information and recurses into children.

## Dependencies
Depends on `toy/AST.h` for node definitions and on LLVM ADT/support utilities including `TypeSwitch`, casting helpers, `interleaveComma`, `Twine`, and `raw_ostream`.

## Integration Points
The chapter `toyc.cpp` driver calls `dump(*moduleAST)` for `-emit=ast`. The output format reflects the parser's tree structure and is a quick regression signal for source locations, literal dimensions, function prototypes, and statement ordering.

## Risks
The dumper assumes AST ownership and invariants are valid; it casts literal children to either number or literal and will assert if malformed nodes appear. Output goes to `llvm::errs()`, so tests must capture stderr. The formatting is intended for humans/tutorial checks rather than a stable machine-readable schema.

## Test/Build Signals
Build signal is successful compilation of the chapter target with `parser/AST.cpp` included. Runtime signal is `toyc-ch1 -emit=ast <file.toy>` or the corresponding later chapter target producing an indented AST with `Module`, `Function`, `Proto`, `Block`, and expression entries.

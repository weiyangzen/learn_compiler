# Research: sources/llvm-project/mlir/examples/toy/Ch7/include/toy/Parser.h

## Purpose
Implements the chapter 7 recursive-descent parser for Toy. It converts lexer tokens into AST records, now including top-level struct definitions, struct literals, named typed declarations, and member access syntax.

## Important APIs/Data Structures
Primary class is `Parser`, which owns a `Lexer &`. Major methods include `parseModule`, `parseReturn`, literal parsers, `parseCallExpr`, `parseIdentifierExpr`, `parseExpression`, declaration parsing, `parseBlock`, `parsePrototype`, `parseDefinition`, `parseStruct`, `getTokPrecedence`, and `parseError`.

## Control Flow
`parseModule` primes the lexer and loops over `def` and `struct` records until EOF. Expressions parse primaries and binary RHS according to precedence; `.` has the highest listed precedence. Blocks parse declarations, returns, calls, and generic expressions separated by semicolons. Struct definitions parse declaration lists without initializers.

## Dependencies
Depends on Toy AST and lexer, LLVM algorithms/string helpers/raw output, and STL optional, map, vector, and utility headers.

## Integration Points
Used by `toyc.cpp` in `parseInputFile`. Its AST output is consumed by `MLIRGen.cpp` and can be inspected through `AST.cpp`.

## Risks
Parser performs little semantic checking: unknown variables, functions, struct type names, and member names are handled later. `.` is parsed as a generic binary op, so MLIRGen must validate RHS and struct membership. Empty struct definitions are not explicitly guarded.

## Test/Build Signals
Signals include parse errors with source locations and AST dump output. Tests should cover top-level function/struct ordering, typed function parameters, struct literals, field access, and malformed literals/declarations.

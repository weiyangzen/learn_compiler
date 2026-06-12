# Research: sources/llvm-project/mlir/examples/toy/Ch5/include/toy/Parser.h

## Purpose
Implements a recursive-descent parser for Toy source. It consumes tokens from `Lexer` and produces the AST defined in `AST.h`.

## Important APIs/data structures
The main type is `Parser`, with `parseModule` as the public API. Private parsers handle definitions, prototypes, blocks, declarations, returns, expressions, binary operator RHS, primaries, identifiers/calls, tensor literals, numbers, parenthesized expressions, and type shapes.

## Control flow
`parseModule` primes the lexer and repeatedly parses function definitions until EOF. Function definitions parse a prototype and block. Blocks parse declarations, returns, or expressions separated by semicolons. Expressions parse a primary and then use precedence climbing for binary operators.

## Dependencies
Depends on Toy AST/Lexer, LLVM string/STL helpers, raw streams, and STL maps/vectors/optional.

## Integration points
Used by `toyc.cpp` after `LexerBuffer` construction. Its AST output is consumed by AST dumping and MLIR generation.

## Risks
The parser intentionally performs no semantic checks such as variable declaration, function existence, or type compatibility. It recognizes `-` precedence but MLIR generation does not implement subtraction. `consume` uses lexer assertions, so malformed parser assumptions can abort debug builds.

## Test/build signals
Signals are `toyc-ch5 -emit=ast` and `-emit=mlir` on functions, blocks, declarations with and without shapes, returns with and without expressions, nested tensor literals, calls, print, and binary precedence cases.

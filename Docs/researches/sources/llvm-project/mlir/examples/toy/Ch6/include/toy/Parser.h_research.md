# Research: sources/llvm-project/mlir/examples/toy/Ch6/include/toy/Parser.h

## Purpose
Implements the Chapter 6 Toy recursive-descent parser. This file is byte-identical to the listed Chapter 5 parser.

## Important APIs/data structures
The key public API is `Parser::parseModule()`. Private routines parse functions, prototypes, blocks, declarations, return statements, expressions, binary operators, primaries, calls, tensor literals, numeric literals, parenthesized expressions, and shape types.

## Control flow
Parsing starts by priming the lexer, then consumes a sequence of function definitions. Blocks parse semicolon-separated statements. Expressions use primary parsing plus precedence climbing for `+`, `-`, and `*`.

## Dependencies
Depends on Toy AST/Lexer and LLVM utilities for strings, STL helpers, diagnostics, and raw output.

## Integration points
Used by `toyc.cpp`; its AST output is consumed by AST dumping and MLIR generation.

## Risks
No semantic checks are performed. `-` is parsed at expression level, but the listed MLIR generator only handles `+` and `*`. Parser errors print diagnostics and return null rather than recover.

## Test/build signals
`toyc-ch6 -emit=ast` on valid and malformed input is the main parser signal; `-emit=mlir` catches parser/MLIRGen mismatches.

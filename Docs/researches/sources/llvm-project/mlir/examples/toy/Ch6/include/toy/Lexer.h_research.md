# Research: sources/llvm-project/mlir/examples/toy/Ch6/include/toy/Lexer.h

## Purpose
Implements the Chapter 6 Toy lexer. This file is byte-identical to the listed Chapter 5 lexer.

## Important APIs/data structures
Important types are `Location`, `Token`, abstract `Lexer`, and `LexerBuffer`. Public APIs expose current token, token advancement, token consumption, identifier/number values, and source locations.

## Control flow
`getTok` skips whitespace, recognizes keywords and identifiers, parses simple numeric literals, skips `#` comments, handles EOF, and returns punctuation as ASCII tokens. `LexerBuffer` feeds one line at a time from a memory buffer.

## Dependencies
Depends on LLVM `StringRef`, STL strings/shared pointers, C character classification, and numeric conversion.

## Integration points
Used by Chapter 6 `Parser.h` and `toyc.cpp`, with locations passed through AST nodes into MLIR diagnostics.

## Risks
Numeric validation is permissive. `consume` asserts on mismatches. Lexing depends on the input memory buffer staying alive for the parser duration.

## Test/build signals
`toyc-ch6 -emit=ast` on representative Toy files validates tokenization and location tracking.

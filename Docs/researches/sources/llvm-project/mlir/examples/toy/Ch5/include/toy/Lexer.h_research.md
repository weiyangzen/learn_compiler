# Research: sources/llvm-project/mlir/examples/toy/Ch5/include/toy/Lexer.h

## Purpose
Implements the Toy lexer used by the parser. It tokenizes identifiers, keywords, numeric literals, punctuation, comments, and tracks file/line/column locations.

## Important APIs/data structures
Important types are `Location`, `Token`, abstract `Lexer`, and concrete `LexerBuffer`. Public lexer APIs include `getCurToken`, `getNextToken`, `consume`, `getId`, `getValue`, `getLastLocation`, `getLine`, and `getCol`.

## Control flow
`getNextToken` calls private `getTok`. `getTok` skips whitespace, records token location, scans identifiers and keywords, scans simple numeric strings, skips `#` comments, handles EOF, or returns punctuation as ASCII token values. `getNextChar` refills lines through virtual `readNextLine`; `LexerBuffer` implements it over an in-memory buffer.

## Dependencies
Depends on LLVM `StringRef`, STL string/shared pointer utilities, C character classification, and `strtod`.

## Integration points
Used by `Parser.h` and `toyc.cpp` through `LexerBuffer`. Location values are embedded into AST nodes and later MLIR diagnostics.

## Risks
Number scanning permits multiple dots and relies on `strtod`, so malformed numbers can be accepted partially. `LexerBuffer::readNextLine` uses pointer bounds carefully but assumes buffer lifetime outlives lexing. `consume` asserts instead of emitting parse errors.

## Test/build signals
`toyc-ch5 -emit=ast` on files with comments, whitespace, keywords, identifiers with underscores, numbers, literals, and punctuation validates the lexer behavior.

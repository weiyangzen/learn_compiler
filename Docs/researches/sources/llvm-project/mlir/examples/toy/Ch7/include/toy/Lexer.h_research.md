# Research: sources/llvm-project/mlir/examples/toy/Ch7/include/toy/Lexer.h

## Purpose
Implements the chapter 7 Toy lexer abstraction. It tokenizes Toy source text, tracks file/line/column locations, and provides a buffer-backed lexer used by the compiler driver.

## Important APIs/Data Structures
Defines `Location`, token enum values including `tok_return`, `tok_var`, `tok_def`, `tok_struct`, `tok_identifier`, and `tok_number`, plus classes `Lexer` and `LexerBuffer`. Public methods include `getCurToken`, `getNextToken`, `consume`, `getId`, `getValue`, and location accessors.

## Control Flow
`getNextToken()` delegates to private `getTok()`. The lexer skips whitespace, recognizes identifiers and keywords, parses decimal-ish numbers with `strtod`, skips `#` comments, returns EOF, or returns punctuation as ASCII tokens. `LexerBuffer::readNextLine` supplies one line at a time from an in-memory buffer.

## Dependencies
Depends on LLVM `StringRef`, STL memory/string/cstdlib, and `assert` through use in inline methods.

## Integration Points
Used by `Parser.h` and `toyc.cpp`. Locations flow into AST nodes and later MLIR `FileLineColLoc` generation.

## Risks
Number parsing accepts repeated dots because validation is delegated to `strtod`. `LexerBuffer::readNextLine` works over raw char pointers and must receive a stable buffer. The lexer is intentionally simple and does not support string literals or multi-character operators.

## Test/Build Signals
Parser tests indirectly exercise lexing. Useful direct signals are correct tokenization of `struct`, identifiers, comments, nested braces/brackets, and line/column locations in parse errors.

# Research: sources/llvm-project/mlir/examples/toy/Ch4/include/toy/Lexer.h

## Purpose
Defines the Toy lexer abstraction and memory-buffer lexer used by Ch4. It converts Toy source characters into token values while tracking file, line, and column locations for parser diagnostics and AST nodes.

## Important APIs/Data Structures
- `toy::Location` stores a shared filename plus line and column.
- `enum Token` defines punctuation tokens by ASCII value and negative values for EOF, keywords, identifiers, and numbers.
- `toy::Lexer` exposes `getCurToken`, `getNextToken`, `consume`, `getId`, `getValue`, and source-location accessors.
- `Lexer::getTok()` recognizes identifiers/keywords, numeric literals, comments beginning with `#`, whitespace, EOF, and punctuation.
- `LexerBuffer` implements `readNextLine()` over a `[begin, end]` memory buffer.

## Control Flow
The parser repeatedly calls `getNextToken()` or `consume()`. Internally, `getTok()` skips whitespace, snapshots the token start location, scans token-specific character sequences, and leaves one character of lookahead in `lastChar`. `getNextChar()` advances through `curLineBuffer`, asking the derived lexer for another line when the current one is exhausted.

## Dependencies
Depends on `llvm::StringRef` and the C/C++ standard library for character scanning, strings, memory ownership, and numeric conversion with `strtod`.

## Integration Points
`toyc.cpp` creates a `LexerBuffer` from an LLVM memory buffer and passes it to `Parser`. Parser code relies on token values and on `getLastLocation()` to attach source locations to AST nodes and parse diagnostics.

## Risks
Number lexing accepts any sequence of digits and dots and relies on `strtod`, so malformed numbers may be partially accepted. `consume()` asserts rather than returns a recoverable error when the parser's expectation is wrong. The memory-buffer lexer assumes the source buffer remains alive for the lifetime of lexing.

## Test/Build Signals
Parser and driver tests indirectly validate this file: `toyc-ch4 -emit=ast` should tokenize keywords, comments, punctuation, identifiers, numbers, and tensor literal brackets correctly. Location-sensitive AST output and parse errors are useful signals for line/column behavior.

# Research: sources/llvm-project/mlir/lib/AsmParser/Lexer.cpp

## Purpose
`Lexer.cpp` implements the MLIR textual lexer. It turns a source buffer into `Token` objects, emits lexical diagnostics, tracks code-completion positions, skips comments/whitespace, and encodes source locations as MLIR `FileLineColLoc` values.

## Important APIs/data structures
- `Lexer::Lexer` selects the parsing buffer from `llvm::SourceMgr`, initializes `curBuffer`, `curPtr`, and optional `codeCompleteLoc`.
- `Lexer::lexToken` is the main token dispatch loop.
- Lexing helpers include `lexAtIdentifier`, `lexBareIdentifierOrKeyword`, `skipComment`, `lexEllipsis`, `lexNumber`, `lexPrefixedIdentifier`, and `lexString`.
- `isPunct` defines extra identifier punctuation for suffix ids: `$`, `.`, `_`, and `-`.
- `emitError` reports through MLIR diagnostics and returns a `Token::error`.

## Control Flow
`lexToken` repeatedly skips whitespace/comments, checks code completion and EOF, then dispatches by the current character. Bare identifiers become keywords or integer type tokens. Numeric lexing distinguishes decimal integers, hex integers, and decimal floating literals. Prefixed identifiers cover `#`, `%`, `^`, and `!`, while `@` accepts bare or quoted symbol names. Strings are scanned with MLIR escape rules and can yield code-completion tokens if the completion point lies inside the string.

## Dependencies
This file depends on `Lexer.h`, `Token.h`, MLIR diagnostics/location/context support, code completion context, LLVM string utilities, source manager support, and C character classification.

## Integration Points
`ParserState` owns one `Lexer` and seeds `curToken` from it. `Parser` consumes tokens, resets lexer pointers during dialect symbol and decimal parsing, and asks the lexer to encode locations. `Token.cpp` interprets token spelling produced here. `AsmParserState.cpp` duplicates enough string scanning logic to convert source locations to ranges.

## Risks
The lexer uses raw pointers into the source buffer; completion, reset, and EOF handling are pointer-sensitive. Hex integer parsing intentionally tokenizes `0xi32` as `0` plus an identifier-like remainder. `.` must be an ellipsis and errors otherwise, so floating literals require a leading digit before the dot. String escape validation must stay consistent with `Token::getStringValue`.

## Test/build signals
Lexical behavior is tested indirectly through parser tests. Useful direct signals include invalid-character diagnostics, comment skipping, integer type recognition, prefixed identifiers, code completion inside identifiers/strings, string escapes and bad escapes, ellipsis parsing, and EOF/nul handling.

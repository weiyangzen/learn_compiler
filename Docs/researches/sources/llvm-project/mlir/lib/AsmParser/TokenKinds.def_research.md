# Research: sources/llvm-project/mlir/lib/AsmParser/TokenKinds.def

## Purpose
`TokenKinds.def` is the central token inventory for MLIR assembly lexing and parsing. It is designed for repeated inclusion under different macro definitions so clients can generate enum cases, spelling tables, keyword recognizers, or category-specific logic without duplicating token lists.

## Important APIs/data structures
- Required/optional macros: `TOK_MARKER`, `TOK_IDENTIFIER`, `TOK_LITERAL`, `TOK_PUNCTUATION`, and `TOK_KEYWORD`.
- Marker tokens: `eof`, `error`, and `code_complete`.
- Identifier token classes cover bare names and MLIR-prefixed identifiers: `@`, `#`, `%`, `^`, and `!`.
- Literal token classes include floating literals, integers, strings, and integer type spellings such as `i4`, `si8`, and `ui16`.
- Punctuation entries map enum names to exact spellings, including common delimiters/operators and file metadata sentinels.
- Keywords include builtin type and grammar words such as `memref`, `tensor`, `vector`, `complex`, floating-point keywords, affine operators, and location/attribute markers.

## Control Flow
Clients define one or more category macros, include this file, and receive a deterministic expansion in source order. If no token macro is defined, the file emits a preprocessor error. Undefined category macros are defaulted to no-ops, allowing clients to select only the token categories they need.

## Dependencies
This file has no runtime dependencies. It depends on disciplined macro inclusion and cleanup. `Token.h` includes it to generate `Token::Kind`; lexer and spelling implementations include it for recognition and lookup tables.

## Integration Points
The file is the contract between lexer output and parser expectations. `TypeParser.cpp` depends on keyword entries like `kw_memref`, `kw_tensor`, `kw_complex`, integer and float type keywords, punctuation such as `less`, `greater`, `star`, `question`, and identifiers used for dimension-list `x` handling. Adding or renaming a token requires coordinated lexer, parser, and spelling-table updates.

## Risks
- Keyword ordering is documented as alphabetized; violating that convention hurts maintainability and may conflict with generated lookup assumptions elsewhere.
- Adding a keyword can change how previously valid bare identifiers are tokenized.
- Punctuation spellings must match lexer longest-match behavior, especially multi-character spellings such as `->`, `...`, `{-#`, and `#-}`.
- Because the file undefines all macros at the end, include sites must define macros immediately before inclusion.

## Test/build signals
Compilation of `Token.h` inclusion sites validates macro shape. Lexer/parser tests should cover every newly added keyword or punctuation spelling. Assembly round-trip tests are important for detecting tokenization changes that alter user-visible MLIR syntax.

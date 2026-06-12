# Research: sources/llvm-project/mlir/lib/Tools/PDLL/Parser/Lexer.h

## Purpose
This header declares the PDLL lexer and token representation used by the parser.

## Important APIs/data structures
`Token` stores a `Kind` discriminator and spelling slice into a source buffer. It provides kind predicates, location accessors, keyword classification, string literal detection, and `getStringValue`. `Lexer` stores the source manager, current buffer ID, current buffer slice, cursor pointer, diagnostic engine, default-handler flag, and optional code-completion location.

## Control Flow
Clients construct a `Lexer` with a source manager, diagnostic engine, and optional completion context, then repeatedly call `lexToken`. The lexer can switch into included files with `pushInclude`, reset its cursor with `resetPointer`, and emit diagnostics through `emitError` helpers. Private helper methods form tokens and lex each token class.

## Dependencies
The header depends on MLIR support aliases, LLVM `StringRef`, `SMLoc`, `SourceMgr`, and forward declarations for PDLL code completion and diagnostics.

## Integration Points
This is the parser-facing contract for PDLL lexing. `Lexer.cpp` implements it, `Parser.cpp` consumes it, and code-completion clients influence tokenization through `CodeCompleteContext`.

## Risks
Token spellings are non-owning slices into source-manager buffers, so source buffers must outlive tokens. Dependent keywords are classified as keywords but may be treated as identifiers in parser contexts. Cursor reset is powerful and can create confusing parser behavior if used with invalid pointers.

## Test/build signals
Build signal is successful compilation of `MLIRPDLLParser`. Functional signals include token classification tests, source-location range tests, string-value unescaping tests, include handling, and parser tests that depend on dependent keyword behavior.

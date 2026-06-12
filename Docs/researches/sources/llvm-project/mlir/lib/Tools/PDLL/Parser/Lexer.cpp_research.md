# Research: sources/llvm-project/mlir/lib/Tools/PDLL/Parser/Lexer.cpp

## Purpose
This file implements lexical analysis for PDLL source text, including tokenization, string unescaping, include handling, diagnostics, and code-completion token support.

## Important APIs/data structures
Key APIs are `Token::getStringValue`, `Lexer::Lexer`, `Lexer::pushInclude`, `Lexer::lexToken`, and lexing helpers for comments, directives, identifiers, numbers, and strings. Token kinds are declared in `Lexer.h`.

## Control Flow
Construction initializes the main source buffer, optional code-completion pointer, and a default diagnostic handler if needed. `lexToken` consumes characters, skips whitespace/comments, checks for code completion, and dispatches punctuation, directives, strings, numbers, identifiers, or errors. EOF from an included file returns to the parent include location. `lexString` handles normal strings, string blocks delimited by `[{` and `}]`, escapes, multiline rules, and completion inside strings.

## Dependencies
The file depends on lexer declarations, AST diagnostics, code-completion context, LLVM string helpers, string switching, and source manager support.

## Integration Points
The PDLL parser consumes tokens from this lexer. Diagnostic output routes through `ast::DiagnosticEngine` and LLVM `SourceMgr`. Code-completion clients rely on `code_complete` and `code_complete_string` tokens.

## Risks
String unescaping asserts that invalid escapes were caught during lexing. Include return state depends on source manager parent include locations. Whitespace skipping is recursive via `lexToken`, though ordinary runs are bounded by input length.

## Test/build signals
Signals include lexer tests for keywords, dependent keywords, directives, punctuation, numeric literals, comments, string blocks, escapes, include files, EOF behavior, diagnostics, and code completion inside and outside strings.

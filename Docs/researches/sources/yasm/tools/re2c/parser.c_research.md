# Research: sources/yasm/tools/re2c/parser.c

## Purpose
`parser.c` implements a recursive-descent parser for the re2c regex/rule language and orchestrates scanning, generation, and source-line output for each `/*!re2c` block.

## Important APIs/Data Structures
- Static parser state: `accept`, `spec`, `Scanner *in`, `curtok`, `peektok`, `yylval`, and `peekval`.
- `yyparse()` parses named definitions and rules.
- `parse_expr()`, `parse_diff()`, `parse_term()`, `parse_factor()`, and `parse_primary()` implement precedence.
- `yylex()` handles one-token lookahead over `Scanner_scan()`.
- `parse(FILE *, FILE *)` is the external driver.

## Control Flow
`parse()` writes a generated banner, creates a scanner, copies input through `Scanner_echo()` until a re2c block appears, parses that block into a combined alternation of rule regexes, emits code with `genCode()`, and resumes copying. Within `yyparse()`, `ID = expr;` defines symbols; otherwise `expr [/ expr] CODE` becomes a rule with priority order.

## Dependencies
It depends on `scanner.c` for tokens, `parser.h` for token constants and `yystype`, `actions.c` for regex construction, `globals.h` for filenames/line options, and `code.c` through `genCode()`.

## Integration Points
This file is the central integration between lexical scanning of `.re` source and the regex/DFA/codegen pipeline. `main.c` calls `parse()` exactly once per invocation.

## Risks
Parser state is static and not reentrant. Error handling exits through `Scanner_fatal()`. The generated banner says `0.9.1-C`, while `PACKAGE_VERSION` is `1.0.0`, which may confuse reproducibility/version checks.

## Test/Build Signals
Inputs should cover definitions, references, alternation, difference, concatenation, closures, counted closures, trailing context, missing semicolons, missing code blocks, and line directive output with and without `-i`.

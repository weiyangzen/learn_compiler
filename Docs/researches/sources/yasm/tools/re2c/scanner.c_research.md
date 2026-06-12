# Research: sources/yasm/tools/re2c/scanner.c

## Purpose
`scanner.c` is the generated lexical scanner for re2c source files. It copies ordinary source text, detects re2c blocks, tokenizes regex syntax inside those blocks, and captures user action code.

## Important APIs/Data Structures
- `Scanner_init()` initializes buffer and line state.
- `fill()` compacts/grows the input buffer and appends a NUL sentinel at EOF.
- `Scanner_echo()` emits non-re2c text and detects `/*!re2c` plus max-fill directives.
- `Scanner_scan()` returns parser tokens and fills `yylval`.
- `Scanner_fatal()` reports line/column and exits.

## Control Flow
The scanner maintains cursor, token, marker, line, and buffer pointers. `Scanner_echo()` loops until a re2c block begins or EOF is reached. `Scanner_scan()` handles whitespace, identifiers, strings, ranges, closures, counted closures, nested comments, and braced action code before returning tokens to `parser.c`.

## Dependencies
It depends on `scanner.h`, `parse.h`, `globals.h`, and `parser.h`, plus regex builders such as `strToRE()`, `ranToRE()`, `invToRE()`, and `mkDot()`.

## Integration Points
`parser.c` calls `Scanner_echo()` and `Scanner_scan()` through `yylex()`. `Makefile.inc` also ships `scanner.re` and `bootstrap/scanner.c`, indicating this file is generated but checked in.

## Risks
Generated pointer code is sensitive to refill and EOF edge cases. Because action-code scanning tracks nested braces and strings, malformed user code can produce hard exits. Any manual change risks divergence from the source `.re` specification.

## Test/Build Signals
Tokenization tests should cover comments, strings with escapes, inverted ranges, dot, counted closures, nested braced code, EOF inside code/string/range, and multiple source lines for accurate diagnostics.

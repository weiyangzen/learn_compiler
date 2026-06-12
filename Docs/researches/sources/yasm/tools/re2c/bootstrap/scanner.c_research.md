# Research: sources/yasm/tools/re2c/bootstrap/scanner.c

## Purpose
`bootstrap/scanner.c` is a pre-generated scanner implementation used to bootstrap re2c without requiring re2c to regenerate its own scanner first.

## Important APIs/Data Structures
- Implements `Scanner_init()`, `Scanner_echo()`, `Scanner_scan()`, and `Scanner_fatal()` against the `Scanner` structure from `scanner.h`.
- Uses generated re2c labels, `YYCURSOR`, `YYLIMIT`, `YYMARKER`, and `YYFILL` macros.
- Returns parser tokens such as `ID`, `CODE`, `RANGE`, `STRING`, `CLOSE`, and `CLOSESIZE` through `yylval`.

## Control Flow
`Scanner_echo()` copies ordinary input to output until it finds a `/*!re2c` block or max-fill directive. `Scanner_scan()` tokenizes regex definitions and action code inside the block, with nested handling for comments and braced code.

## Dependencies
It depends on `scanner.h`, `parse.h`, `globals.h`, and `parser.h`. It mirrors `scanner.c`, so both rely on the same token and parser contracts.

## Integration Points
Build and distribution rules include this file so the embedded re2c can be built from a release tarball. It is an integration fallback for regenerating scanner sources.

## Risks
Because it is generated code, manual edits can drift from `scanner.re` and `scanner.c`. Its buffer refill logic uses raw pointers and must preserve token, marker, and line state exactly across reallocations.

## Test/Build Signals
A clean build using the bootstrap scanner and successful processing of representative `.re` inputs are the main signals. Comparing behavior with `scanner.c` can catch drift.

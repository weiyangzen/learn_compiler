# Research: sources/yasm/tools/re2c/examples/rexx/rexx.l

## Purpose
`rexx.l` is a re2c lexer specification example for REXX-like tokens, including operators, keywords, symbols, constants, literals, whitespace stripping, and nested comments.

## Important APIs/Data Structures
- Defines scanner control macros (`CURSOR`, `LOADCURSOR`, `ADVANCE`, `CHECK`, `MARK`, `REVERT`, `RETURN`) expected by generated code.
- `ScanToken()` returns token constants such as `OP_PLUS`, `RX_ADDRESS`, `SU_SYMBOL`, and `SU_EOF`.
- `StripToken()` skips blanks/comments and returns whether blanks were observed.
- Regex definitions include character classes, case-insensitive keyword pieces, string forms, and trailing-context literal suffixes.

## Control Flow
`ScanToken()` initializes cursor state, enters generated re2c blocks, updates line counters on newlines, returns operators and keywords by priority, then falls back to constants, symbols, literals, EOF, or error. `StripToken()` loops over whitespace and nested comments before returning.

## Dependencies
It includes `scanio.h` and `scanner.h`, and depends on external `ScanCB` state, token enums, `uchar`, `bool`, and `ScanFill()`. The fill implementation is supplied by `scanio.c`.

## Integration Points
This example demonstrates how client code embeds re2c blocks and provides the scanner runtime macros. It is packaged by `Makefile.inc` for users studying re2c integration.

## Risks
The file is an example and may depend on headers not present in the listed subset. Token priority is order-sensitive, especially keywords versus symbol patterns and literal suffix trailing context.

## Test/Build Signals
A strong signal is regenerating this file with the embedded re2c, compiling it with its companion headers/runtime, and scanning representative REXX inputs with keywords, comments, literals, and line boundaries.

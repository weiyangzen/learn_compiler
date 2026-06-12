# Research: sources/yasm/tools/re2c/scanner.h

## Purpose
`scanner.h` declares the scanner state structure and scanner functions used by the re2c parser.

## Important APIs/Data Structures
- `Scanner` stores input stream, buffer pointers (`bot`, `tok`, `ptr`, `cur`, `pos`, `lim`, `top`, `eof`), and token/line counters.
- `Scanner_init()` and inline `Scanner_new()` allocate/initialize scanner state.
- `Scanner_echo()` copies ordinary source until re2c blocks.
- `Scanner_scan()` returns parser tokens.
- Inline `Scanner_token()` and `Scanner_line()` expose current token text and line.

## Control Flow
The inline helpers snapshot token text as a `SubStr` over the current buffer and return current line state. Real scanning flow is implemented in `scanner.c`.

## Dependencies
It includes `token.h`, which brings in `SubStr` support through token definitions.

## Integration Points
`parser.c` owns a `Scanner *in` and uses this API for both block detection and token consumption. Generated scanner code depends on the exact field names in `Scanner`.

## Risks
`Scanner_token()` returns a slice into the mutable scanner buffer; callers must copy if they need persistence. `Scanner_new()` does not check `malloc()` failure.

## Test/Build Signals
Successful scanner/parser compilation validates field and prototype compatibility. Runtime tests that force buffer growth help catch invalid token slice lifetimes.

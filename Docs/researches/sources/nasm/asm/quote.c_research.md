# Research: sources/nasm/asm/quote.c

## Purpose
Implements NASM string quoting, unquoting, and quoted-string skipping. It converts byte buffers into NASM-safe quoted literals and parses NASM/C-style escape sequences back into in-place byte strings.

## Important APIs/data structures
Public functions are `nasm_quote`, `nasm_quote_cstr`, `nasm_unquote_anystr`, `nasm_unquote`, `nasm_unquote_cstr`, and `nasm_skip_string`. Internal helpers include `emit_utf8`, `ctlbit`, and `enum unq_state`, which drives escape parsing states for backslashes, byte escapes, Unicode escapes, control escapes, and completion.

## Control flow
`nasm_quote` first scans for quote safety and escaped output length, then either wraps the original bytes in single/double quotes or emits backquoted NASM escape syntax. `nasm_unquote_anystr` walks the string in a state machine, rewriting output in place and optionally rejecting selected control characters. `nasm_skip_string` follows similar quote-state rules but only locates the terminator.

## Dependencies
Depends on `compiler.h`, `nasmlib.h`, `quote.h`, `nctype.h`, and `error.h` for allocation, assertions, numeric digit decoding, and diagnostics.

## Integration points
Used by the standard scanner to parse `TOKEN_STR` values and by any caller that must serialize arbitrary strings as NASM syntax. `quote.h` exposes the callable contract and control-character masks.

## Risks
Escape parsing is subtle around malformed numeric escapes, embedded NULs, Unicode range handling, and control-character truncation. The in-place unquote contract means callers must pass mutable buffers.

## Test/build signals
Build coverage comes through assembler scanner/parser compilation. Useful tests include quoted strings with every escape form, unterminated quotes, disallowed control bytes, embedded NULs, and UTF-8 emission from `\u`/`\U`.

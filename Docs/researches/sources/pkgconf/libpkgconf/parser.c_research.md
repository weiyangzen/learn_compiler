# Research: sources/pkgconf/libpkgconf/parser.c

## Purpose
`parser.c` implements the generic RFC822-like line parser used for `.pc` package files and cross-personality files.

## Important APIs/data structures
Exports are `pkgconf_parser_parse_buffer` and `pkgconf_parser_parse`. The parser is driven by a 256-entry `pkgconf_parser_operand_func_t` dispatch table and a warning callback. It uses `pkgconf_buffer_t` for mutable line storage.

## Control flow
`pkgconf_parser_parse` loops over `pkgconf_fgetline`, builds `filename:line` warning prefixes, calls `pkgconf_parser_parse_buffer`, then resets the read buffer. Buffer parsing first canonicalizes comments: unescaped `#` starts a comment, escaped `#` is preserved, and other escaped characters keep their backslash. It then parses a key made of alphanumeric, underscore, and dot characters; trims whitespace with warnings in the key/value boundary; captures the operand character (`:` or `=` in current users); trims trailing value whitespace for assignments; and dispatches to the operand handler.

## Dependencies
It depends on `pkgconf_fgetline`, buffer helpers, character classification, and caller-provided parser operations.

## Integration points
`pkg.c` provides handlers for package keyword fields (`:`) and variable assignments (`=`). `personality.c` provides handlers for personality keyword fields.

## Risks
Malformed key detection has subtle character checks, and unsupported operand characters are silently ignored. In-place mutation means callers must pass mutable buffers. Warning callback behavior is caller-defined and must tolerate repeated whitespace diagnostics.

## Test/build signals
Tests should include comments, escaped comments, whitespace before keys, spaces around operands, trailing assignment whitespace, unknown operands, empty lines, continuation lines through `fileio.c`, and dispatch-table coverage for package and personality parsers.

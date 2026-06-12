# Research: sources/pkgconf/libpkgconf/fileio.c

## Purpose
`fileio.c` implements `pkgconf_fgetline`, the line reader used by the RFC822-style parser. It normalizes physical input lines into logical `.pc` lines, including continuation handling.

## Important APIs/data structures
The single exported API is `pkgconf_fgetline(pkgconf_buffer_t *buffer, FILE *stream)`. It appends into `pkgconf_buffer_t`, uses `PKGCONF_ITEM_SIZE` as the stack read chunk, and returns whether a line was read successfully.

## Control flow
The function repeatedly calls `fgets`, scans each character, and tracks whether the previous byte was an unconsumed backslash. A backslash before newline or CRLF suppresses the line break and continues reading the next physical line. Ordinary escaped characters preserve the backslash. At exit it trims a final newline and carriage return, returns `false` only when no data was read or when `ferror` reports failure.

## Dependencies
It depends on `stdinc.h` for standard I/O and sizes, `libpkgconf.h` for buffer helpers, and the buffer module for push/trim/last-character behavior.

## Integration points
`parser.c` calls `pkgconf_fgetline` in its file parse loop. This means all package and personality parsing inherits the continuation and CRLF normalization rules from this file.

## Risks
The function appends to the provided buffer rather than resetting it; callers must clear the buffer between lines, as `parser.c` does. Continuation state is local to one call, so a trailing backslash at EOF preserves literal behavior only through current logic. Very long lines depend on dynamic buffer growth in `pkgconf_buffer_push_byte`.

## Test/build signals
Tests should include LF, CRLF, final line without newline, backslash continuations, literal backslashes before non-newline bytes, empty files, long lines over `PKGCONF_ITEM_SIZE`, and simulated stream errors.

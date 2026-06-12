# Research: sources/uclibc-ng/utils/StringEscape.c

## Purpose
Provides small string escaping and unescaping helpers for gettext PO utilities.

## Important APIs/Data Structures
- `size_t escape(char *in, char *out, size_t outsize)` converts control characters and quotes/backslashes to C-style escape sequences.
- `size_t unescape(char *in, char *out, size_t outsize)` converts supported escape sequences back to raw characters.

## Control Flow
Both functions scan the input until NUL or until the output buffer has only reserved space left, write converted characters, NUL-terminate output, and return the number of output bytes excluding the terminator.

## Dependencies
Uses `<stddef.h>`, and `unescape()` additionally uses `assert()` and `abort()`.

## Integration Points
Declared in `StringEscape.h`; used by `poparser.c` to decode PO strings and by `msgmerge.c` to re-escape output strings.

## Risks
`escape()` silently truncates output when `outsize` is too small. `unescape()` aborts on unknown escape sequences and asserts on trailing backslashes. Hex and octal escapes are explicitly unimplemented. Some `escape()` cases write literal vertical-tab/form-feed characters after a backslash rather than the printable letters used by `unescape()`.

## Test/Build Signals
Unit tests should cover newline, carriage return, tab, quote, backslash, question mark, form feed, backspace/single quote unescape, unknown escapes, trailing backslash, and small output buffers.

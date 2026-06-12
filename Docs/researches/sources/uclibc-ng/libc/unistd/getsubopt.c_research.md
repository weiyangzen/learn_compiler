# Research: sources/uclibc-ng/libc/unistd/getsubopt.c

## Purpose

Provides the GNU-style `getsubopt` implementation.

## Important APIs/Data Structures

Uses `strchrnul`, `memchr`, `strncmp`, token arrays, and `valuep` for optional values or unknown suboption text.

## Control Flow

The function finds the next comma, finds an `=` before it, matches the key segment against tokens, NUL-terminates the current token, advances `optionp`, and returns token index or `-1` with `valuep` pointing to the unknown token.

## Dependencies

Depends on `<stdlib.h>` and `<string.h>`.

## Integration Points

Integrated when GNU getsubopt support is selected in `Makefile.in`.

## Risks

Differences from the SUSv3 compact version matter for unknown-token `valuep` behavior and empty input handling.

## Test/Build Signals

Signals are parser tests for known/unknown keys, values, empty input, and in-place token splitting.

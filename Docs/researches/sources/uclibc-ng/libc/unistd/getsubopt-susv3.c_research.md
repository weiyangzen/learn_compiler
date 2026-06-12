# Research: sources/uclibc-ng/libc/unistd/getsubopt-susv3.c

## Purpose

Provides a compact SUSv3 `getsubopt` implementation.

## Important APIs/Data Structures

Uses `strchr`, `strlen`, `strncmp`, token arrays, and output pointers `opt`/`val`.

## Control Flow

The function splits the current comma-delimited token in place, detects an optional `=value`, compares the key against `keys`, updates `*opt` to the next token, and returns the matching index or `-1`.

## Dependencies

Depends on `<stdlib.h>` and `<string.h>`.

## Integration Points

Integrated when GNU getsubopt is not selected or SUSv3 behavior is requested by configuration.

## Risks

The function mutates the input string; callers passing string literals will fail just as with standard `getsubopt` expectations.

## Test/Build Signals

Signals are tests for comma-separated options, key=value, unknown keys, empty tail, and pointer advancement.

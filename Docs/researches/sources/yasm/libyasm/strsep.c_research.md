# Research: sources/yasm/libyasm/strsep.c

## Purpose

`strsep.c` provides `yasm__strsep()`, a portable token splitter for systems lacking `strsep()`.

## Important APIs/Data Structures

The exported API is `char *yasm__strsep(char **stringp, const char *delim)`. It mutates the input buffer by replacing delimiters with NUL and updates `*stringp` to the next scan position or NULL.

## Control Flow

When `HAVE_STRSEP` is defined, the wrapper delegates to libc. Otherwise it returns NULL if `*stringp` is NULL, scans each character against the delimiter set, terminates the current token on delimiter or final NUL, updates `*stringp`, and returns the token start.

## Dependencies

The file defines `NO_STRING_INLINES` before including `util.h` and relies on the platform configuration macro `HAVE_STRSEP`.

## Integration Points

String parsing code can call the Yasm wrapper to preserve empty fields and avoid conditional platform code.

## Risks

The function writes into the input string, so callers must not pass string literals or read-only buffers. An empty delimiter string causes only the terminating NUL to match, returning the whole remaining string.

## Test and Build Signals

Signals include tokenization preserving empty tokens, correct NULL termination at end of input, and clean builds on platforms both with and without native `strsep()`.

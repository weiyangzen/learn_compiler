# Research: sources/uclibc-ng/libc/stdio/_READ.c

## Purpose
Implements raw read-side transfer from a `FILE` stream into a byte buffer.

## Important APIs/Data Structures
`__stdio_READ(FILE *stream, unsigned char *buf, size_t bufsize)` returns bytes read and sets stream EOF/error flags.

## Control Flow
After validation and assertions, it caps reads to `SSIZE_MAX`, calls internal `__READ` which may dispatch to custom stream read or `read(2)`, then updates EOF/error state.

## Dependencies
Depends on `_stdio.h`, `read`, `custom stream macros`, `and FILE` buffering state.

## Integration Points
Called by `_rfill.c`, `fgetc.c`, wide input, scanf, and any unbuffered read path.

## Risks
It does not retry `EINTR` in the active code; callers see error state instead of transparent retry.

## Test/Build Signals
Tests should cover normal read, EOF, read errors, custom read callbacks, and large `bufsize` capping.

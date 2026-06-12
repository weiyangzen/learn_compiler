# Research: sources/uclibc-ng/libc/stdio/_rfill.c

## Purpose
Refills a buffered reading stream from its backing source.

## Important APIs/Data Structures
`__stdio_rfill(FILE *stream)` reads into `stream->__bufstart`, resets `__bufpos`, and returns bytes available.

## Control Flow
It validates reading state and empty buffer, calls `__stdio_READ`, then sets `__bufpos` to start and `__bufread` to start plus bytes read.

## Dependencies
Depends on `_stdio.h` and `_READ.c`.

## Integration Points
Used by `fgetc`, wide input, scanf, and any macro-assisted buffer refill path.

## Risks
Only compiled with `__STDIO_BUFFERS`; assertions require no ungots and a nonempty buffer.

## Test/Build Signals
Tests should cover refill success, EOF/error propagation, buffer pointer reset, and disabled getc macro expectations.

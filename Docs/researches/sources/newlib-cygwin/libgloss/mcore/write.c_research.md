# Research: sources/newlib-cygwin/libgloss/mcore/write.c

## Purpose
Serial-style write syscall.

## Important APIs/Data Structures
`_write(int fd, char *buf, int nbytes)`, external `outbyte`.

## Control Flow
Iterates over the buffer, emits carriage return before newline, outputs each byte, and returns the requested length.

## Dependencies
`glue.h` and board `outbyte`.

## Integration Points
Backs stdout/stderr and raw diagnostics for the CMB library.

## Risks
Ignores fd and cannot report partial writes or device failure.

## Test/Build Signals
Runtime signal is CRLF-translated console output.

# Research: sources/newlib-cygwin/libgloss/mcore/read.c

## Purpose
Serial-style read syscall.

## Important APIs/Data Structures
`_read(int fd, char *buf, int nbytes)`, external `inbyte`.

## Control Flow
Reads characters one at a time, stops after newline or carriage return after appending NUL, and returns the number read before the break.

## Dependencies
`glue.h` and board `inbyte`.

## Integration Points
Feeds newlib `read` and stdio input for CMB-style targets.

## Risks
Ignores fd, does not handle `inbyte` EOF specially, and can write a terminator at `buf[nbytes]` when the last byte is newline.

## Test/Build Signals
Runtime signal is line-oriented input from the low-level device.

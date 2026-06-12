# Research: sources/newlib-cygwin/libgloss/mcore/lseek.c

## Purpose
Non-seekable descriptor implementation.

## Important APIs/Data Structures
`_lseek(int fd, off_t offset, int whence)`.

## Control Flow
Sets `errno` to `ESPIPE` and returns `-1`.

## Dependencies
`<sys/types.h>`, `<errno.h>`, `glue.h`.

## Integration Points
Tells stdio and libc there is no seekable filesystem.

## Risks
All descriptors, even hypothetical files, are treated as pipes/serial devices.

## Test/Build Signals
Runtime signal is `ESPIPE` on seek.

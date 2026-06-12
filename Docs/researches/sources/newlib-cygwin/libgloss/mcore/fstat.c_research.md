# Research: sources/newlib-cygwin/libgloss/mcore/fstat.c

## Purpose
Character-device `fstat` stub.

## Important APIs/Data Structures
`_fstat(int fd, struct stat *buf)`.

## Control Flow
Marks the descriptor as `S_IFCHR`, sets block size to zero, and returns success.

## Dependencies
`<sys/stat.h>` and `glue.h`.

## Integration Points
Supports stdio/newlib code that queries descriptor metadata.

## Risks
All descriptors are reported as character devices regardless of validity.

## Test/Build Signals
Runtime signal is successful `fstat` with `st_mode` character bit.

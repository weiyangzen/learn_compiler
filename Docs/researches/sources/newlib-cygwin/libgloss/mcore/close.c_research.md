# Research: sources/newlib-cygwin/libgloss/mcore/close.c

## Purpose
No-op close syscall for the CMB-style MCore runtime.

## Important APIs/Data Structures
`_close(int fd)`.

## Control Flow
Returns success immediately and ignores the descriptor.

## Dependencies
`glue.h` for libgloss declarations.

## Integration Points
Lets newlib close descriptors without a filesystem backend.

## Risks
Reports success even for invalid descriptors.

## Test/Build Signals
Runtime signal is `close` returning 0.

# Research: sources/newlib-cygwin/libgloss/mcore/open.c

## Purpose
No-filesystem open stub.

## Important APIs/Data Structures
`_open(const char *buf, int flags, int mode)`.

## Control Flow
Sets `errno` to `EIO` and returns `-1`.

## Dependencies
`<errno.h>` and `glue.h`.

## Integration Points
Provides a failing backend for newlib `open` on bare CMB targets.

## Risks
Cannot distinguish unsupported paths, flags, or devices.

## Test/Build Signals
Runtime signal is `open` failure with `EIO`.

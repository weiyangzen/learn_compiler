# Research: sources/newlib-cygwin/libgloss/mcore/unlink.c

## Purpose
No-filesystem unlink stub.

## Important APIs/Data Structures
`_unlink(char *path)`.

## Control Flow
Sets `errno` to `EIO` and returns `-1`.

## Dependencies
`<errno.h>` and `glue.h`.

## Integration Points
Completes the set of failing filesystem operations for bare CMB/newlib use.

## Risks
No path validation or differentiated errno is provided.

## Test/Build Signals
Runtime signal is `unlink` failure with `EIO`.

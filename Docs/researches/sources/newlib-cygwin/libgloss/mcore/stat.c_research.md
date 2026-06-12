# Research: sources/newlib-cygwin/libgloss/mcore/stat.c

## Purpose
No-filesystem `stat` stub.

## Important APIs/Data Structures
`_stat(const char *path, struct stat *buf)`.

## Control Flow
Sets `errno` to `EIO` and returns `-1`.

## Dependencies
`<sys/stat.h>`, `<errno.h>`, `glue.h`.

## Integration Points
Supports libc path queries by failing predictably on bare targets.

## Risks
All paths fail identically; `buf` is not populated.

## Test/Build Signals
Runtime signal is `stat` failure with `EIO`.

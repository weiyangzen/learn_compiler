# Research: sources/newlib-cygwin/newlib/libc/posix/isatty.c

## Purpose
`isatty.c` implements the public `isatty` wrapper.

## Important APIs/data structures
The public API is `int isatty(int fd)`. It delegates directly to the low-level `_isatty(fd)` hook.

## Control flow
There is a single call path: return `_isatty(fd)`.

## Dependencies
The file includes `<unistd.h>` and `<reent.h>`. It depends on `_isatty` being supplied either by `_isatty.c` in this directory or by the target.

## Integration points
This wrapper exposes the standard POSIX API while preserving Newlib's underscore-prefixed syscall hook convention. It pairs with `_isatty.c` in fallback builds.

## Risks
All actual terminal detection and errno behavior are inherited from `_isatty`. If both target and fallback `_isatty` definitions are linked, duplicate symbols may result depending on build configuration.

## Test/build signals
Tests should verify public `isatty` forwards results and errno from `_isatty`. Build signals include successful linkage with exactly one `_isatty` implementation.

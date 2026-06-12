# Research: sources/newlib-cygwin/libgloss/mips/hal/link.c

## Purpose
Stub implementation of POSIX `link` for bare-metal HAL targets without filesystem link support.

## Important APIs/data structures
Exports `link(const char *oldname, const char *newname)`. It sets `errno` to `EIO` and returns `-1`.

## Control flow
Both path arguments are explicitly ignored, then the function reports a generic I/O error.

## Dependencies
Depends on `<errno.h>`.

## Integration points
Satisfies newlib syscall requirements for applications that reference `link`, while communicating that hard links are unsupported.

## Risks
Using `EIO` rather than `ENOSYS` or `EPERM` may affect portable application fallback behavior.

## Test/build signals
Linking should resolve `link`. Runtime tests should confirm it fails and sets `errno` consistently.

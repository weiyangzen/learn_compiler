# Research: sources/newlib-cygwin/newlib/libc/posix/_isatty.c

## Purpose
`_isatty.c` provides a fallback low-level `_isatty` implementation that classifies file descriptors using `fstat` and character-device mode bits.

## Important APIs/data structures
The public low-level API is `int _isatty(int fd)`. It uses `struct stat`, `fstat`, `S_ISCHR`, and sets `errno` to `EBADF` or `ENOTTY` on failure/non-terminal cases.

## Control flow
The function calls `fstat(fd, &buf)`. If `fstat` fails, it sets `errno = EBADF` and returns 0. If the descriptor is a character device, it returns 1. Otherwise it sets `errno = ENOTTY` and returns 0.

## Dependencies
The file includes `<sys/stat.h>` and `<errno.h>`, and depends on a working `fstat` implementation. It is compiled as part of the POSIX directory when enabled.

## Integration points
`isatty.c` wraps this low-level `_isatty` symbol for the public `isatty` API. Targets may provide their own syscall-level `_isatty`; this fallback is described as a simple implementation so programs can run.

## Risks
A character device is not always a terminal, so this can return true for devices that are not interactive ttys. It overwrites `errno` after any `fstat` failure with `EBADF`, losing more specific target errors. Targets with stronger terminal semantics should override it.

## Test/build signals
Tests should cover invalid descriptors, regular files, pipes if available, and character devices. Build signals include successful linkage with `isatty.c` and availability of `fstat`/`S_ISCHR` for the target.

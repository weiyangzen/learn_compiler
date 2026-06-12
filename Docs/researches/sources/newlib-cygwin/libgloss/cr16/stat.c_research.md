# Research: sources/newlib-cygwin/libgloss/cr16/stat.c

## Purpose

`stat.c` provides a CR16 low-level `_stat()` stub. Because this runtime does not model a target filesystem for path status queries, it always reports an I/O error.

## Important APIs and Data Structures

- Exports `int _stat(const char *path, struct stat *buf)`.
- Uses `struct stat` from `<sys/stat.h>`.
- Sets `errno = EIO`.

## Control Flow

`_stat` ignores the path and buffer contents, sets `errno` to `EIO`, and returns `-1`.

## Dependencies

The file depends on newlib headers for `_ansi.h`, `sys/stat.h`, and `errno.h`. It has no simulator host-service dependency.

## Integration Points

This source is included in `libsim.a` and satisfies libc's low-level `stat` requirement. Code that asks for descriptor status should use `_fstat`, which returns character-device metadata, while pathname status always fails here.

## Risks

Programs that rely on `stat` for filesystem discovery or existence checks will fail even if host-backed `_open` works. The implementation does not distinguish error cases or populate `buf`.

## Test and Build Signals

Signals include `_stat` consistently returning `-1`, `errno` becoming `EIO`, and successful links for programs that reference `stat` even though runtime pathname status is unsupported.

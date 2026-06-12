# Research: sources/newlib-cygwin/libgloss/v850/access.c

## Purpose

`access.c` implements a local V850 `access` check by using `stat` and mode bits instead of a monitor-specific access syscall.

## Important APIs/Data Structures

- Public entry point: `access(const char *fn, int flags)`.
- Uses `struct stat`, `stat()`, `S_IFDIR`, `S_IWRITE`, and `W_OK`.
- Directories always pass after a successful `stat`; write checks require `S_IWRITE`.

## Control Flow

`access` calls `stat(fn, &s)`. If `stat` fails it returns `-1`; if the path is a directory it returns success; if the caller requested write access, it checks `S_IWRITE`; otherwise it returns success.

## Dependencies

The file depends on `<fcntl.h>`, `<sys/stat.h>`, and `<unistd.h>`, with the actual path lookup delegated to the V850 `stat` implementation.

## Integration Points

It complements the trap-backed `stat.c` by implementing a POSIX convenience API in the C library layer.

## Risks

The logic is simplified: it ignores real/effective ids, read/execute bits, and errno assignment for denied write access. Directory detection uses mode bits directly.

## Test/Build Signals

A runtime smoke test should exercise nonexistent paths, directories, writable files, and non-writable files through the simulator's `stat` backend.

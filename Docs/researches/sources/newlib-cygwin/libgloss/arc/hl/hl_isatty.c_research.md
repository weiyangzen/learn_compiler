# Research: sources/newlib-cygwin/libgloss/arc/hl/hl_isatty.c

## Purpose

`hl_isatty.c` implements terminal detection over ARC hostlink.

## Important APIs and Data Structures

Important APIs are `_hl_isatty(int fd)` and `_isatty(int fd)`. It sends `HL_SYSCALL_ISATTY` with format `i:i`.

## Control Flow

`_hl_isatty` asks the host whether the descriptor is a terminal. Message failure sets `errno = ENOSYS` and returns `-1`; public `_isatty` delegates.

## Dependencies

It depends on errno, stdint, unistd, `hl_toolchain.h`, and `hl_api.h`.

## Integration Points

This file supports libc `isatty` and stdio behavior in hostlink builds.

## Risks

Return and errno semantics depend on hostlink support. Some backends may not distinguish all descriptor types accurately.

## Test and Build Signals

Build signals are resolved `_isatty`. Runtime signals include true results for console fds and sensible failures for unsupported hostlink.

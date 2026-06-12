# Research: sources/newlib-cygwin/libgloss/aarch64/truncate.c

## Purpose

`truncate.c` provides an explicit unsupported stub for path-based file truncation on AArch64 libgloss.

## Important APIs and Data Structures

The only API is `truncate(const char *path, off_t length)`, which sets `errno = ENOSYS` and returns `-1`.

## Control Flow

Control flow is a single failure path and does not inspect the path or length arguments.

## Dependencies

It depends on `<errno.h>` and `<sys/types.h>` for `off_t`.

## Integration Points

The file is packaged into `librdimon.a` to satisfy libc references even though the semihosting backend lacks a truncate operation.

## Risks

Programs must not assume host files are resized under rdimon. Test suites should treat `ENOSYS` as the expected capability result.

## Test and Build Signals

Build signals are symbol resolution for `truncate`. Runtime signals are deterministic failure with `errno == ENOSYS`.

# Research: sources/newlib-cygwin/libgloss/aarch64/ftruncate.c

## Purpose

`ftruncate.c` provides an explicit unsupported stub for `ftruncate` on AArch64 libgloss.

## Important APIs and Data Structures

The only API is `ftruncate(int file, off_t length)`, which sets `errno = ENOSYS` and returns `-1`.

## Control Flow

Control flow is a single failure path independent of file descriptor or length.

## Dependencies

It depends on `<errno.h>` and `<sys/types.h>` for `off_t`.

## Integration Points

The file is included in `librdimon.a` so libc links resolve `ftruncate` even when the semihosting monitor has no truncate operation.

## Risks

Applications expecting real file truncation must handle `ENOSYS`. Ignoring the failure can hide data-management bugs in hosted tests.

## Test and Build Signals

Build signals are symbol resolution for `ftruncate`. Runtime tests should assert return `-1` and `errno == ENOSYS`.

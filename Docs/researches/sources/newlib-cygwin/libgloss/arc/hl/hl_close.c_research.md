# Research: sources/newlib-cygwin/libgloss/arc/hl/hl_close.c

## Purpose

`hl_close.c` implements hostlink-backed file close.

## Important APIs and Data Structures

Important APIs are `_hl_close(int fd)` and public `_close(int fd)`. The hostlink syscall is `HL_SYSCALL_CLOSE` with format `i:i`.

## Control Flow

`_hl_close` sends the descriptor and reads a return code. If the hostlink message fails, it sets `errno = ENOSYS` and returns `-1`; otherwise it returns the host-provided result. `_close` delegates directly.

## Dependencies

It depends on errno, stdint, unistd, `hl_toolchain.h`, and `hl_api.h`.

## Integration Points

This file is part of the `libhl.a` POSIX-like file API used by stdio and by `hl-stub.c` stat synthesis.

## Risks

The code assumes the host encodes errors in the returned result or message failure; errno mapping is limited for host-side close errors.

## Test and Build Signals

Build signals are resolved `_close`. Runtime signals include descriptors closing on the host and `ENOSYS` for missing hostlink support.

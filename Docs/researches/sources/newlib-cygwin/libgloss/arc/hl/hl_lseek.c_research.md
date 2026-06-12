# Research: sources/newlib-cygwin/libgloss/arc/hl/hl_lseek.c

## Purpose

`hl_lseek.c` implements hostlink-backed file seek.

## Important APIs and Data Structures

Important APIs are `_hl_lseek(int,off_t,int)` and `_lseek(int,off_t,int)`. It sends `HL_SYSCALL_LSEEK` with descriptor, offset, whence, and return offset.

## Control Flow

`_hl_lseek` sends the seek request and reads a 32-bit result into an `off_t`. Message failure sets `errno = ENOSYS` and returns `-1`; `_lseek` delegates.

## Dependencies

It depends on errno, stdint, stddef, sys/types, unistd, `hl_toolchain.h`, and `hl_api.h`.

## Integration Points

This file supports stdio positioning and filesystem operations in `libhl.a`.

## Risks

The hostlink packet format uses 32-bit integer packing, which can constrain offsets on wider `off_t` targets. Host-side errno mapping is limited.

## Test and Build Signals

Build signals are resolved `_lseek`. Runtime signals include correct seek positions for small files and expected failures on invalid descriptors or unsupported hosts.

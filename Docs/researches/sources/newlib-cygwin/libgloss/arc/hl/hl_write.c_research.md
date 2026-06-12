# Research: sources/newlib-cygwin/libgloss/arc/hl/hl_write.c

## Purpose

`hl_write.c` implements hostlink-backed write.

## Important APIs and Data Structures

Important APIs are `_hl_write(int,const char *,size_t)` and `_write(int,const char *,size_t)`. It chunks transfers according to `_hl_iochunk_size()` and uses `HL_SYSCALL_WRITE`.

## Control Flow

`_hl_write` loops over the buffer, caps each packet at the hostlink IO chunk size, sends fd and pointer data, and accumulates bytes reported written. It stops on short write and maps message failure to `ENOSYS`.

## Dependencies

It depends on errno, stdint, stddef, unistd, `hl_toolchain.h`, and `hl_api.h`.

## Integration Points

This file supports stdout, stderr, stdio, and file output in hostlink builds.

## Risks

Short writes terminate the loop, so partial output must be handled by callers. Pointer payload sizes must fit protocol limits.

## Test and Build Signals

Build signals are resolved `_write`. Runtime signals include correct console/file output and chunked large writes.

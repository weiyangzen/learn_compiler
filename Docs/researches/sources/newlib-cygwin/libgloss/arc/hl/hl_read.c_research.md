# Research: sources/newlib-cygwin/libgloss/arc/hl/hl_read.c

## Purpose

`hl_read.c` implements hostlink-backed read.

## Important APIs and Data Structures

Important APIs are `_hl_read(int,void *,size_t)` and `_read(int,void *,size_t)`. Reads are chunked using `_hl_iochunk_size()` and `HL_SYSCALL_READ` with pointer payloads.

## Control Flow

`_hl_read` loops until the requested count is satisfied or the host returns a short read. Each iteration caps the transfer at the hostlink IO chunk size, sends fd/buffer/chunk length, and accumulates bytes read. Message failure sets `ENOSYS`.

## Dependencies

It depends on errno, stdint, stddef, unistd, `hl_toolchain.h`, and `hl_api.h`.

## Integration Points

This file supports stdio input and file reads in `libhl.a`.

## Risks

Large reads depend on correct chunking and pointer packing. Short-read handling ends the loop, so host behavior determines EOF semantics.

## Test and Build Signals

Build signals are resolved `_read`. Runtime signals include correct stdin/file input, chunked large reads, and `ENOSYS` when hostlink is absent.

# Research: sources/newlib-cygwin/libgloss/arc/hl/hl_open.c

## Purpose

`hl_open.c` implements hostlink-backed file open and maps newlib open flags into hostlink flags.

## Important APIs and Data Structures

Important APIs are `_hl_open_flags_map(int)`, `_hl_open(const char *,int,mode_t)`, and `_open(const char *,int,...)`. The flag map handles read/write mode plus create, truncate, append, and exclusive bits.

## Control Flow

`_open` extracts the optional mode argument, maps newlib flags to hostlink-compatible values, sends `HL_SYSCALL_OPEN` with path, flags, and mode, and returns the host descriptor or `ENOSYS` on message failure.

## Dependencies

It depends on errno, stdarg, stdint, stat/types, fcntl, `hl_toolchain.h`, and `hl_api.h`.

## Integration Points

This file is the entry point for file creation/opening used by stdio, `_stat` synthesis, and application code under hostlink.

## Risks

Flag translation is intentionally partial; unsupported flags may be dropped. Variadic mode extraction must match callers passing `O_CREAT`.

## Test and Build Signals

Build signals are resolved `_open`. Runtime signals include correct host files opened for common read, write, create, append, truncate, and exclusive cases.

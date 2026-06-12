# Research: sources/newlib-cygwin/libgloss/arc/hl/hl_fstat.c

## Purpose

`hl_fstat.c` implements file status retrieval over ARC hostlink using a GNU IO extension.

## Important APIs and Data Structures

Important data is `struct _hl_stat`, a hostlink-specific status layout. Important APIs are `_hl_fstat_map`, `_hl_fstat(int,struct stat *)`, and `_fstat(int,struct stat *)`.

## Control Flow

`_hl_fstat` sends `_user_hostlink` with vendor `HL_GNUIO_EXT_VENDOR_ID`, opcode `HL_GNUIO_EXT_FSTAT`, and descriptor argument. On success it maps hostlink fields into newlib `struct stat`; otherwise `_fstat` sets errno and returns failure.

## Dependencies

It depends on stat/types headers, stdarg/stdint, errno, unistd, `hl_toolchain.h`, and `hl_api.h`.

## Integration Points

This file provides metadata for stdio, `isatty`, and `stat` synthesis in hostlink builds.

## Risks

The hostlink `_hl_stat` layout must match host tooling. ARC64 disables compatible hostlink fstat elsewhere, showing this interface is ABI-sensitive.

## Test and Build Signals

Build signals are `_fstat` available in `libhl.a` for ARC. Runtime signals include correct mode, size, timestamps, and block metadata from host files.

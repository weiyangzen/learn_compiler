# Research: sources/newlib-cygwin/libgloss/mips/uhi/uhi_fstat.c

## Purpose
Implements libc `fstat` through UHI and translates the UHI stat layout into the host C library's `struct stat`.

## Important APIs/Data Structures
Exports `fstat(int file, struct stat *sbuf)`. Uses `struct uhi_stat` from `uhi_stat.h`, compile-time `__check` layout assertions, operation `__MIPS_UHI_FSTAT`, and register arguments `$4`/`$5`.

## Control Flow
The function issues a UHI fstat call into a local UHI stat buffer, sets `errno` on failure, and on success copies fields from `struct uhi_stat` into the caller's `struct stat`, with LP64-specific handling where needed.

## Dependencies
Includes standard stat/type headers, `<errno.h>`, `<mips/uhi_syscalls.h>`, `<mips/hal.h>`, and `"uhi_stat.h"`.

## Integration Points
Provides newlib's file metadata syscall in the UHI backend and shares the UHI stat wire format with `uhi_stat.c`.

## Risks
The translation is layout-sensitive across ABIs. A host/runtime mismatch in `struct stat` sizes or time fields can produce corrupted metadata.

## Test/Build Signals
Compile for O32/N32/N64 and run `fstat` on stdin/stdout and real opened files, checking mode, size, block counts, and errno on invalid descriptors.

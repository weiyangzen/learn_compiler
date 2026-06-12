# Research: sources/uclibc-ng/libc/sysdeps/linux/microblaze/bits/kernel_stat.h

## Purpose

This header defines microblaze kernel `stat`/`stat64` structures used by libc wrappers to translate kernel file metadata.

## Important APIs and Data Structures

Macros: `_BITS_STAT_STRUCT_H.; typedefs: none declared; structs: kernel_stat`, `timespec`, `kernel_stat64`.; function declarations: none declared

## Control Flow

There is no executable flow; it declares the exact field order and padding consumed by stat-family syscall wrappers.

## Dependencies

It depends on `<bits/kernel_types.h>` and the Linux kernel stat ABI for this architecture.

## Integration Points

It integrates `stat`, `fstat`, `lstat`, `and large-file variants with the kernel return layout before libc exposes public struct stat`.

## Risks

Padding, field order, and inode/device widths are ABI-sensitive. A mismatch causes corrupted file sizes, modes, timestamps, or inode numbers.

## Test/Build Signals

Build signals are stat wrapper compilation and structure-size checks. Runtime signals are stat calls on known files, large files, devices, and timestamp fields.

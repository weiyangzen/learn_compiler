# Research: sources/uclibc-ng/libc/sysdeps/linux/common/statx_cp.h

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/common/statx_cp.h` declares the statx-to-stat copy helpers shared by the stat wrapper implementations.

## Important APIs and Data Structures

Public prototypes include `__cp_stat64_statx`, `__cp_stat_statx`.

Data declarations cover structs `stat64`, `statx`, `stat`.

## Control Flow

There is no runtime control flow. Preprocessor guards select declarations and constants for the active architecture/configuration, and including translation units consume those definitions during compilation.

## Dependencies

Dependencies are limited to the generic uClibc Linux sysdeps framework and the kernel ABI mirrored by this file.

## Integration Points

This header is included by common Linux libc source or by installed user-facing headers, so its definitions must stay ABI-compatible with the Linux kernel and uClibc public headers.

## Risks

Large-file and 64-bit time/offset handling is sensitive to word size, argument ordering, and kernel syscall variants; mistakes can silently corrupt offsets or timestamps on 32-bit targets.

Header drift from the kernel ABI or from uClibc feature macros can break source compatibility or produce wrong structure sizes for applications.

## Test and Build Signals

Compile smoke tests that include the header with representative feature macros and check structure sizes/constants against kernel headers.

Configuration coverage should include 32-bit versus 64-bit word size, time64/large-file switches, and syscall-present/syscall-absent builds when applicable.

# Research: sources/uclibc-ng/libc/sysdeps/linux/common/xstatconv.h

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/common/xstatconv.h` declares internal stat conversion helpers and exposes the conversion contract used by stat-family wrappers.

## Important APIs and Data Structures

Public prototypes include `__xstat_conv`, `__xstat32_conv`, `__xstat64_conv`.

Data declarations cover structs `stat`, `kernel_stat`, `kernel_stat64`, `stat64`.

## Control Flow

There is no runtime control flow. Preprocessor guards select declarations and constants for the active architecture/configuration, and including translation units consume those definitions during compilation.

## Dependencies

Includes used by this file are `features.h`, `bits/kernel_stat.h`.

## Integration Points

This header is included by common Linux libc source or by installed user-facing headers, so its definitions must stay ABI-compatible with the Linux kernel and uClibc public headers.

## Risks

Large-file and 64-bit time/offset handling is sensitive to word size, argument ordering, and kernel syscall variants; mistakes can silently corrupt offsets or timestamps on 32-bit targets.

Header drift from the kernel ABI or from uClibc feature macros can break source compatibility or produce wrong structure sizes for applications.

## Test and Build Signals

Compile smoke tests that include the header with representative feature macros and check structure sizes/constants against kernel headers.

Configuration coverage should include 32-bit versus 64-bit word size, time64/large-file switches, and syscall-present/syscall-absent builds when applicable.

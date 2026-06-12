# Research: sources/uclibc-ng/libc/sysdeps/linux/csky/bits/kernel_stat.h

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/csky/bits/kernel_stat.h` is a CSKY uClibc header for kernel stat structure layout. It publishes constants, types, prototypes, or architecture feature macros that other libc files include to match the kernel/user ABI.

## Important APIs and Data Structures

Data declarations cover structs `kernel_stat`, `timespec`, `kernel_stat64`.

Important macros/constants include `STAT_HAVE_NSEC`, `STAT64_HAS_BROKEN_ST_INO`.

## Control Flow

There is no runtime control flow. Preprocessor guards select declarations and constants for the active architecture/configuration, and including translation units consume those definitions during compilation.

## Dependencies

As a CSKY sysdeps file, it depends on the CSKY register ABI, compiler predefined macros, and adjacent CSKY bits headers.

## Integration Points

This header is included by CSKY libc source or by installed user-facing headers, so its definitions must stay ABI-compatible with the Linux kernel and uClibc public headers.

## Risks

Large-file and 64-bit time/offset handling is sensitive to word size, argument ordering, and kernel syscall variants; mistakes can silently corrupt offsets or timestamps on 32-bit targets.

Header drift from the kernel ABI or from uClibc feature macros can break source compatibility or produce wrong structure sizes for applications.

Architecture-local constants must stay consistent with the compiler ABI and the Linux kernel port for that architecture.

## Test and Build Signals

Cross-build the CSKY uClibc port and verify compiler/assembler acceptance of the port-specific headers or assembly.

Compile smoke tests that include the header with representative feature macros and check structure sizes/constants against kernel headers.

Configuration coverage should include 32-bit versus 64-bit word size, time64/large-file switches, and syscall-present/syscall-absent builds when applicable.

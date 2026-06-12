# Research: sources/uclibc-ng/libc/sysdeps/linux/csky/bits/kernel_types.h

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/csky/bits/kernel_types.h` is a CSKY uClibc header for kernel-facing primitive typedefs. It publishes constants, types, prototypes, or architecture feature macros that other libc files include to match the kernel/user ABI.

## Important APIs and Data Structures

Data declarations cover typedefs `__kernel_dev_t`, `__kernel_ino_t`, `__kernel_mode_t`, `__kernel_nlink_t`, `__kernel_off_t`, `__kernel_pid_t`, `__kernel_ipc_pid_t`, `__kernel_uid_t`.

## Control Flow

There is no runtime control flow. Preprocessor guards select declarations and constants for the active architecture/configuration, and including translation units consume those definitions during compilation.

## Dependencies

As a CSKY sysdeps file, it depends on the CSKY register ABI, compiler predefined macros, and adjacent CSKY bits headers.

## Integration Points

This header is included by CSKY libc source or by installed user-facing headers, so its definitions must stay ABI-compatible with the Linux kernel and uClibc public headers.

## Risks

Header drift from the kernel ABI or from uClibc feature macros can break source compatibility or produce wrong structure sizes for applications.

Architecture-local constants must stay consistent with the compiler ABI and the Linux kernel port for that architecture.

## Test and Build Signals

Cross-build the CSKY uClibc port and verify compiler/assembler acceptance of the port-specific headers or assembly.

Compile smoke tests that include the header with representative feature macros and check structure sizes/constants against kernel headers.

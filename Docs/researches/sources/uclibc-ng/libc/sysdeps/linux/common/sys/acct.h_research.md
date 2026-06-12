# Research: sources/uclibc-ng/libc/sysdeps/linux/common/sys/acct.h

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/common/sys/acct.h` is a common Linux uClibc header for process accounting declarations. It publishes constants, types, prototypes, or architecture feature macros that other libc files include to match the kernel/user ABI.

## Important APIs and Data Structures

Public prototypes include `acct`.

Data declarations cover structs `acct`, `acct_v3; typedefs comp_t`.

Important macros/constants include `ACCT_COMM`, `ACCT_BYTEORDER`, `AHZ`.

## Control Flow

There is no runtime control flow. Preprocessor guards select declarations and constants for the active architecture/configuration, and including translation units consume those definitions during compilation.

## Dependencies

Includes used by this file are `features.h`, `endian.h`, `time.h`, `sys/types.h`.

## Integration Points

This header is included by common Linux libc source or by installed user-facing headers, so its definitions must stay ABI-compatible with the Linux kernel and uClibc public headers.

## Risks

Header drift from the kernel ABI or from uClibc feature macros can break source compatibility or produce wrong structure sizes for applications.

## Test and Build Signals

Compile smoke tests that include the header with representative feature macros and check structure sizes/constants against kernel headers.

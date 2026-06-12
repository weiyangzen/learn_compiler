# Research: sources/uclibc-ng/libc/sysdeps/linux/cris/jmpbuf-offsets.h

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/cris/jmpbuf-offsets.h` is a CRIS uClibc header for assembly offsets for CRIS jump buffers. It publishes constants, types, prototypes, or architecture feature macros that other libc files include to match the kernel/user ABI.

## Important APIs and Data Structures

Important macros/constants include `JB_SP`.

## Control Flow

There is no runtime control flow. Preprocessor guards select declarations and constants for the active architecture/configuration, and including translation units consume those definitions during compilation.

## Dependencies

As a CRIS sysdeps file, it depends on the CRIS register ABI, assembler syntax, and adjacent CRIS bits headers.

## Integration Points

This header is included by CRIS libc source or by installed user-facing headers, so its definitions must stay ABI-compatible with the Linux kernel and uClibc public headers.

## Risks

Header drift from the kernel ABI or from uClibc feature macros can break source compatibility or produce wrong structure sizes for applications.

Architecture-local constants must stay consistent with the compiler ABI and the Linux kernel port for that architecture.

## Test and Build Signals

Cross-build the CRIS uClibc port and inspect generated objects/start files for expected symbols.

Compile smoke tests that include the header with representative feature macros and check structure sizes/constants against kernel headers.

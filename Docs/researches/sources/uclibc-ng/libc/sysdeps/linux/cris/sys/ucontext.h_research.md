# Research: sources/uclibc-ng/libc/sysdeps/linux/cris/sys/ucontext.h

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/cris/sys/ucontext.h` is a CRIS uClibc header for user context structures. It publishes constants, types, prototypes, or architecture feature macros that other libc files include to match the kernel/user ABI.

## Important APIs and Data Structures

Data declarations cover structs `sigcontext`, `ucontext; typedefs greg_t`, `fpregset_t`, `mcontext_t`.

Important macros/constants include `NGREG`, `R0`, `R1`, `R2`, `R3`, `R4`, `R5`, `R6`, `R7`, `R8`, `R9`, `R10`, `R11`, `R12`.

## Control Flow

There is no runtime control flow. Preprocessor guards select declarations and constants for the active architecture/configuration, and including translation units consume those definitions during compilation.

## Dependencies

Includes used by this file are `features.h`, `signal.h`, `bits/sigcontext.h`.

As a CRIS sysdeps file, it depends on the CRIS register ABI, assembler syntax, and adjacent CRIS bits headers.

## Integration Points

This header is included by CRIS libc source or by installed user-facing headers, so its definitions must stay ABI-compatible with the Linux kernel and uClibc public headers.

## Risks

Header drift from the kernel ABI or from uClibc feature macros can break source compatibility or produce wrong structure sizes for applications.

Architecture-local constants must stay consistent with the compiler ABI and the Linux kernel port for that architecture.

## Test and Build Signals

Cross-build the CRIS uClibc port and inspect generated objects/start files for expected symbols.

Compile smoke tests that include the header with representative feature macros and check structure sizes/constants against kernel headers.

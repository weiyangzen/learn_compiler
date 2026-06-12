# Research: sources/uclibc-ng/libc/sysdeps/linux/cris/bits/syscalls.h

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/cris/bits/syscalls.h` is a CRIS uClibc header for architecture syscall numbering/glue helpers. It publishes constants, types, prototypes, or architecture feature macros that other libc files include to match the kernel/user ABI.

## Important APIs and Data Structures

Important macros/constants include `INTERNAL_SYSCALL_NCS`, `LOAD_ARGS_c_0`, `LOAD_ARGS_asm_0`, `ASM_CLOBBER_0`, `ASM_ARGS_0`, `CHECK_ARGS_asm_0`, `LOAD_ARGS_c_1`, `LOAD_ARGS_asm_1`, `ASM_CLOBBER_1`, `ASM_ARGS_1`, `CHECK_ARGS_asm_1`, `LOAD_ARGS_c_2`, `LOAD_ARGS_asm_2`, `ASM_CLOBBER_2`.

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

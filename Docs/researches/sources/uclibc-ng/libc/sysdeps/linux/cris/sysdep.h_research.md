# Research: sources/uclibc-ng/libc/sysdeps/linux/cris/sysdep.h

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/cris/sysdep.h` is the common Linux sysdeps coordination header, pulling architecture syscall conventions into uClibc wrapper code.

## Important APIs and Data Structures

Assembly/syscall entry macros expose `name`, `name`.

Important macros/constants include `C_LABEL`, `STR`, `END`, `SYS_ify`, `ALIGNARG`, `ASM_TYPE_DIRECTIVE`, `ASM_SIZE_DIRECTIVE`, `PLTJUMP`, `PLTCALL`, `SETUP_PIC`, `TEARDOWN_PIC`, `ENTRY`, `HIDDEN_ENTRY`, `PSEUDO`.

Kernel syscall selectors referenced here include `SYS_ify(syscall_name)`.

## Control Flow

There is no runtime control flow. Preprocessor guards select declarations and constants for the active architecture/configuration, and including translation units consume those definitions during compilation.

## Dependencies

Includes used by this file are `common/sysdep.h`.

It depends on Linux syscall availability/signatures for `SYS_ify(syscall_name)`.

As a CRIS sysdeps file, it depends on the CRIS register ABI, assembler syntax, and adjacent CRIS bits headers.

## Integration Points

This header is included by CRIS libc source or by installed user-facing headers, so its definitions must stay ABI-compatible with the Linux kernel and uClibc public headers.

## Risks

Header drift from the kernel ABI or from uClibc feature macros can break source compatibility or produce wrong structure sizes for applications.

Architecture-local constants must stay consistent with the compiler ABI and the Linux kernel port for that architecture.

## Test and Build Signals

Cross-build the CRIS uClibc port and inspect generated objects/start files for expected symbols.

Compile smoke tests that include the header with representative feature macros and check structure sizes/constants against kernel headers.

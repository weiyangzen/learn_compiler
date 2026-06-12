# Research: sources/uclibc-ng/libc/sysdeps/linux/common/sysdep.h

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/common/sysdep.h` is the common Linux sysdeps coordination header, pulling architecture syscall conventions into uClibc wrapper code.

## Important APIs and Data Structures

Important macros/constants include `C_LABEL`, `END`, `JUMPTARGET`, `ret_ERRVAL`, `cfi_sections`, `cfi_startproc`, `cfi_endproc`, `cfi_def_cfa`, `cfi_def_cfa_register`, `cfi_def_cfa_offset`, `cfi_adjust_cfa_offset`, `cfi_offset`, `cfi_rel_offset`, `cfi_register`.

## Control Flow

There is no runtime control flow. Preprocessor guards select declarations and constants for the active architecture/configuration, and including translation units consume those definitions during compilation.

## Dependencies

Includes used by this file are `sys/syscall.h`.

## Integration Points

This header is included by common Linux libc source or by installed user-facing headers, so its definitions must stay ABI-compatible with the Linux kernel and uClibc public headers.

## Risks

Header drift from the kernel ABI or from uClibc feature macros can break source compatibility or produce wrong structure sizes for applications.

## Test and Build Signals

Compile smoke tests that include the header with representative feature macros and check structure sizes/constants against kernel headers.

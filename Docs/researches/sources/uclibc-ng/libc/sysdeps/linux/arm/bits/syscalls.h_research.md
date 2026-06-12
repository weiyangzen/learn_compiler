# Research: sources/uclibc-ng/libc/sysdeps/linux/arm/bits/syscalls.h

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/arm/bits/syscalls.h` defines architecture syscall wrapper glue for the uClibc-ng arm Linux ABI. It is included indirectly by public libc headers or internal architecture code so C and assembly consumers see the target-specific layout and constants.

## Important APIs/Data Structures

- Includes: `<errno.h>`.
- Defines macros/constants such as `_BITS_SYSCALLS_H`, `DO_CALL`, `INLINE_SYSCALL_NCS`, `INTERNAL_SYSCALL_ARM`, `INTERNAL_SYSCALL_NCS`, `INTERNAL_SYSCALL_ERROR_P`, `LOAD_ARGS_0`, `ASM_ARGS_0`, `LOAD_ARGS_1`, `ASM_ARGS_1`, `LOAD_ARGS_2`, `ASM_ARGS_2`, `LOAD_ARGS_3`, `ASM_ARGS_3`, `LOAD_ARGS_4`, `ASM_ARGS_4`.

## Control Flow

There is no runtime control flow; inclusion order and preprocessor branches define the observable behavior. Conditional paths include `#ifndef _BITS_SYSCALLS_H`, `#ifndef _SYSCALL_H`, `#ifdef __ASSEMBLER__`, `#if defined(__ARM_EABI__)`, `#if defined(__thumb__)`, `#ifndef __thumb__`, which select namespace exposure, feature availability, ABI variants, or compiler-specific definitions.

## Dependencies

This file depends on preprocessor includes `<errno.h>`; the public uClibc header that includes this bits/sys header, plus Linux kernel ABI compatibility.

## Integration Points

It integrates through the corresponding public libc header, which includes this bits header after setting namespace and feature-test macros. Applications see the resulting ABI through standard headers rather than including this file directly.

## Risks

- ABI drift is the main risk: field order, padding, constant values, or feature-test exposure must remain compatible with the Linux kernel and existing binaries for this architecture.

## Test/Build Signals

- Cross-build uClibc for `arm` and ensure this file is compiled or installed only for the intended architecture path.
- Compile smoke tests should include the owning public header, not this bits header directly, with relevant feature-test macros enabled and disabled.

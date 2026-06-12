# Research: sources/uclibc-ng/libc/sysdeps/linux/alpha/bits/syscalls.h

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/alpha/bits/syscalls.h` defines architecture syscall wrapper glue for the uClibc-ng alpha Linux ABI. It is included indirectly by public libc headers or internal architecture code so C and assembly consumers see the target-specific layout and constants.

## Important APIs/Data Structures

- Defines macros/constants such as `_BITS_SYSCALLS_H`, `INLINE_SYSCALL_NCS`, `INTERNAL_SYSCALL_NCS`, `INTERNAL_SYSCALL_DECL`, `INTERNAL_SYSCALL_ERROR_P`, `INTERNAL_SYSCALL_ERRNO`, `inline_syscall_clobbers`, `inline_syscall_r0_asm`, `inline_syscall_r0_out_constraint`, `inline_syscall0`, `inline_syscall1`, `inline_syscall2`, `inline_syscall3`, `inline_syscall4`, `inline_syscall5`, `inline_syscall6`.

## Control Flow

There is no runtime control flow; inclusion order and preprocessor branches define the observable behavior. Conditional paths include `#ifndef _BITS_SYSCALLS_H`, `#ifndef _SYSCALL_H`, `#ifndef __ASSEMBLER__`, `#ifdef HAVE___THREAD`, which select namespace exposure, feature availability, ABI variants, or compiler-specific definitions.

## Dependencies

This file depends on the public uClibc header that includes this bits/sys header, plus Linux kernel ABI compatibility.

## Integration Points

It integrates through the corresponding public libc header, which includes this bits header after setting namespace and feature-test macros. Applications see the resulting ABI through standard headers rather than including this file directly.

## Risks

- ABI drift is the main risk: field order, padding, constant values, or feature-test exposure must remain compatible with the Linux kernel and existing binaries for this architecture.

## Test/Build Signals

- Cross-build uClibc for `alpha` and ensure this file is compiled or installed only for the intended architecture path.
- Compile smoke tests should include the owning public header, not this bits header directly, with relevant feature-test macros enabled and disabled.

# Research: sources/uclibc-ng/libc/sysdeps/linux/mips/__syscall_error.c

## Purpose

This file provides the MIPS hidden C helper used by syscall wrappers when the kernel reports an error through the MIPS syscall convention.

## Important APIs and Data Structures

The sole API is `long __syscall_error(int err_no) attribute_hidden`. It stores `err_no` directly with `__set_errno(err_no)` and returns `-1`, matching MIPS wrappers that move the positive errno from `v0` into `a0` after checking `a3`.

## Control Flow

Control flow receives the positive errno value, writes it to `errno`, and returns `-1` to the public wrapper caller.

## Dependencies

It depends on `<errno.h>`, `<features.h>`, `uClibc's __set_errno`, `and MIPS assembly/C syscall wrappers that follow the a3` error flag convention.

## Integration Points

It is the common failure backend for MIPS syscall stubs such as `pipe.S`, `clone.S`, context code, and generated syscall wrappers.

## Risks

The sign convention differs from MicroBlaze and some other ports. If a wrapper passes a negative value, `errno` will be wrong. PIC calls must also preserve the global pointer before jumping here.

## Test/Build Signals

Build signals are link resolution for hidden `__syscall_error`; runtime signals are failing syscalls that return `-1` while `errno` contains the positive kernel error.

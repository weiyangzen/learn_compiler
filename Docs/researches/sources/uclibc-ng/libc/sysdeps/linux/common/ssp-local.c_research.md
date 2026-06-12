# Research: sources/uclibc-ng/libc/sysdeps/linux/common/ssp-local.c

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/common/ssp-local.c` provides the local stack-smashing protector fail symbol used by compiler-generated calls and aliases it into the main uClibc SSP failure path.

## Important APIs and Data Structures

Functions defined here include `__stack_chk_fail_local`.

## Control Flow

Conditional compilation removes the implementation or chooses fallbacks when syscall numbers, word size, time64, or feature macros differ.

## Dependencies

Includes used by this file are `features.h`.

## Integration Points

The object integrates into libc as the common Linux implementation for `__stack_chk_fail_local`, with aliases exporting the conventional POSIX/Linux names where present.

## Risks

The main risk is configuration skew: syscall numbers, feature macros, aliases, and errno conventions must agree across all supported Linux architectures.

## Test and Build Signals

Build libc with and without the relevant syscall feature macros where possible, then run ABI smoke tests for `ssp-local` success and errno failure paths.

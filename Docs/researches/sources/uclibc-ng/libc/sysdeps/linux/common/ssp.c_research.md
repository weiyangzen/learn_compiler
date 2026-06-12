# Research: sources/uclibc-ng/libc/sysdeps/linux/common/ssp.c

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/common/ssp.c` provides stack-smashing protector failure handling for uClibc, turning compiler-inserted canary failures into libc-visible abort behavior.

## Important APIs and Data Structures

Functions defined here include `do_write`, `do_msg`, `ssp_handler`.

Symbol aliases include `strong_alias(ssp_handler,__stack_chk_fail)`.

Data declarations cover structs `sigaction`.

Important macros/constants include `SSP_SIGTYPE`.

## Control Flow

Alias macros bind internal implementation names to public ABI names and, where needed, hidden libc definitions.

Conditional compilation removes the implementation or chooses fallbacks when syscall numbers, word size, time64, or feature macros differ.

## Dependencies

Includes used by this file are `string.h`, `unistd.h`, `signal.h`, `sys/syslog.h`.

## Integration Points

The object integrates into libc as the common Linux implementation for `do_write`, `do_msg`, `ssp_handler`, with aliases exporting the conventional POSIX/Linux names where present.

Hidden and weak/strong aliases connect internal names to exported symbols without duplicating implementation code.

## Risks

The main risk is configuration skew: syscall numbers, feature macros, aliases, and errno conventions must agree across all supported Linux architectures.

## Test and Build Signals

Build libc with and without the relevant syscall feature macros where possible, then run ABI smoke tests for `ssp` success and errno failure paths.

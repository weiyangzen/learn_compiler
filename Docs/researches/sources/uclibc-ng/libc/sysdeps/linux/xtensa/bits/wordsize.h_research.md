# Research: sources/uclibc-ng/libc/sysdeps/linux/xtensa/bits/wordsize.h

## Purpose

Declares Xtensa user-space word size.

## Important APIs/Data Structures

Defines `__WORDSIZE 32`.

## Control Flow

No runtime flow exists; headers use the macro to select 32-bit ABI declarations.

## Dependencies

Depends on Xtensa uClibc targeting a 32-bit ABI.

## Integration Points

Integrated with public types, stat/off_t variants, pointer-size assumptions, and syscall structures.

## Risks

Changing or misdetecting word size breaks nearly every ABI-visible type.

## Test/Build Signals

Signals are compile-time sizeof pointer/long checks and successful 32-bit Xtensa libc builds.

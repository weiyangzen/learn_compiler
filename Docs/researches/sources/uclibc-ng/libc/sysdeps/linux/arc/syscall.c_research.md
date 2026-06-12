# Research: sources/uclibc-ng/libc/sysdeps/linux/arc/syscall.c

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/arc/syscall.c` implements the syscall implementation for uClibc-ng on arc. It bridges the generic libc interface to target-specific Linux ABI or compiler runtime behavior.

## Important APIs/Data Structures

- Includes: `<features.h>`, `<errno.h>`, `<sys/types.h>`, `<sys/syscall.h>`.
- Implements functions `syscall`.
- References external entry points `syscall`.

## Control Flow

Runtime flow is concentrated in `syscall`. The implementation performs local ABI adaptation and delegates to generic libc helpers or dynamic loader callbacks where appropriate.

## Dependencies

This file depends on preprocessor includes `<features.h>`, `<errno.h>`, `<sys/types.h>`, `<sys/syscall.h>`.

## Integration Points

The source is compiled into the arc sysdeps portion of uClibc and is called by generic libc interfaces, compiler ABI entry points, or dynamic loader support code.

## Risks

- The implementation sits on an ABI boundary, so small signature, errno, aliasing, or structure-conversion mistakes can become user-visible libc regressions.

## Test/Build Signals

- Cross-build uClibc for `arc` and ensure this file is compiled or installed only for the intended architecture path.
- Runtime smoke tests should exercise success and failure paths through the public libc entry point and check errno, aliases, and ABI-visible side effects.

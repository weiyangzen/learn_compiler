# Research: sources/uclibc-ng/libc/sysdeps/linux/arc/sigaction.c

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/arc/sigaction.c` implements the sigaction implementation for uClibc-ng on arc. It bridges the generic libc interface to target-specific Linux ABI or compiler runtime behavior.

## Important APIs/Data Structures

- Includes: `<errno.h>`, `<signal.h>`, `<string.h>`, `<sys/syscall.h>`, `<bits/kernel_sigaction.h>`.
- Defines macros/constants such as `SA_RESTORER`.
- Declares data records including `sigaction`.
- Implements functions `__libc_sigaction`.
- References external entry points `__default_rt_sa_restorer`.
- Publishes aliases/hidden symbols around `__libc_sigaction`, `sigaction`.
- Uses Linux syscall identifiers/wrappers for `rt_sigaction`.

## Control Flow

The C wrapper validates or adapts libc-level arguments, then delegates to the Linux syscall layer (`rt_sigaction`). Return values follow the uClibc syscall wrapper convention, including errno translation on kernel errors.

## Dependencies

This file depends on preprocessor includes `<errno.h>`, `<signal.h>`, `<string.h>`, `<sys/syscall.h>`, `<bits/kernel_sigaction.h>; Linux syscall numbers/wrappers for rt_sigaction`.

## Integration Points

The source is compiled into the arc sysdeps portion of uClibc and is called by generic libc interfaces, compiler ABI entry points, or dynamic loader support code.

## Risks

- The implementation sits on an ABI boundary, so small signature, errno, aliasing, or structure-conversion mistakes can become user-visible libc regressions.
- The restorer flag/path must match kernel expectations; incorrect masks or restorer pointers break signal delivery/return.

## Test/Build Signals

- Cross-build uClibc for `arc` and ensure this file is compiled or installed only for the intended architecture path.
- Runtime smoke tests should exercise success and failure paths through the public libc entry point and check errno, aliases, and ABI-visible side effects.

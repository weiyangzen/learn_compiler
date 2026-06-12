# Research: sources/uclibc-ng/libc/sysdeps/linux/alpha/sigprocmask.c

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/alpha/sigprocmask.c` implements the sigprocmask implementation for uClibc-ng on alpha. It bridges the generic libc interface to target-specific Linux ABI or compiler runtime behavior.

## Important APIs/Data Structures

- Includes: `<features.h>`, `<errno.h>`, `<sys/syscall.h>`, `<signal.h>`, `<string.h>`.
- Implements functions `_syscall2`.
- Publishes aliases/hidden symbols around `sigprocmask`.
- Uses Linux syscall identifiers/wrappers for `osf_sigprocmask`.

## Control Flow

The C wrapper validates or adapts libc-level arguments, then delegates to the Linux syscall layer (`osf_sigprocmask`). Return values follow the uClibc syscall wrapper convention, including errno translation on kernel errors.

## Dependencies

This file depends on preprocessor includes `<features.h>`, `<errno.h>`, `<sys/syscall.h>`, `<signal.h>`, `<string.h>; Linux syscall numbers/wrappers for osf_sigprocmask`.

## Integration Points

The source is compiled into the alpha sysdeps portion of uClibc and is called by generic libc interfaces, compiler ABI entry points, or dynamic loader support code.

## Risks

- The implementation sits on an ABI boundary, so small signature, errno, aliasing, or structure-conversion mistakes can become user-visible libc regressions.

## Test/Build Signals

- Cross-build uClibc for `alpha` and ensure this file is compiled or installed only for the intended architecture path.
- Runtime smoke tests should exercise success and failure paths through the public libc entry point and check errno, aliases, and ABI-visible side effects.

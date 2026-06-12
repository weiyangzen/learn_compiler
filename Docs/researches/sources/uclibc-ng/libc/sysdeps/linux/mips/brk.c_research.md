# Research: sources/uclibc-ng/libc/sysdeps/linux/mips/brk.c

## Purpose

This file implements MIPS `brk`, maintaining uClibc's `__curbrk` state while adapting the Linux `brk` syscall return convention.

## Important APIs and Data Structures

Important APIs/data are hidden `void *__curbrk`, `public hidden int brk(void *addr)`, `INLINE_SYSCALL(brk`, `1`, `addr)`, `and __set_errno(ENOMEM)`.

## Control Flow

`brk` invokes the kernel with the requested address, stores the returned program break in `__curbrk`, compares it with the requested address, returns zero if the kernel reached or passed the request, and reports `ENOMEM` with `-1` otherwise.

## Dependencies

It depends on `<unistd.h>`, `<errno.h>`, `<sys/syscall.h>`, `and Linux's brk` behavior of returning the resulting break rather than a conventional success/error value.

## Integration Points

Memory allocation code uses this as the architecture backend for heap growth. It must stay consistent with generic malloc/sbrk expectations around `__curbrk`.

## Risks

Incorrect comparison semantics can report success after a failed heap extension or vice versa. `__curbrk` must be updated even when the requested break is not reached.

## Test/Build Signals

Build signals are compiling in the MIPS `CSRC-y` list. Runtime signals include `sbrk`/malloc growth tests and failed large `brk` calls setting `ENOMEM`.

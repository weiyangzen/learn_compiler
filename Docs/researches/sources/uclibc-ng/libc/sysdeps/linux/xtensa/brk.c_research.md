# Research: sources/uclibc-ng/libc/sysdeps/linux/xtensa/brk.c

## Purpose

Implements Xtensa `brk` and maintains uClibc-ng hidden `__curbrk` for program-break tracking.

## Important APIs/Data Structures

Defines hidden global `void *__curbrk` and public `brk(void *addr)`. Uses `INLINE_SYSCALL(brk, 1, addr)` and `libc_hidden_def(brk)`.

## Control Flow

`brk` asks the kernel for the requested break, stores the returned break in `__curbrk`, compares it with the requested address, maps short movement to `ENOMEM`, and returns zero on success.

## Dependencies

Depends on `<errno.h>`, `<unistd.h>`, `<sys/syscall.h>`, and the Xtensa inline syscall macros.

## Integration Points

Integrated with allocator/sbrk code that observes `__curbrk` and with generic libc memory management.

## Risks

The pointer comparison assumes Linux `brk` returns the current break on failure. Incorrect syscall wrapping would make malloc-style callers believe the heap moved when it did not.

## Test/Build Signals

Signals are successful Xtensa C compilation and allocator smoke tests that grow and query the program break.

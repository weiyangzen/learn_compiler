# Research: sources/uclibc-ng/include/setjmp.h

## Purpose

`setjmp.h` declares C/POSIX nonlocal jump buffers and functions, with uClibc-ng mapping public `setjmp` to `_setjmp` so the signal mask is not saved by default.

## Important APIs and Data Structures

Key types are `jmp_buf and`, `under POSIX`, `sigjmp_buf`, `both arrays of struct __jmp_buf_tag. APIs include setjmp`, `internal __sigsetjmp`, `_setjmp`, `longjmp`, `optional _longjmp`, `sigsetjmp`, `and siglongjmp; _LIBC` exposes internal longjmp helpers.

## Control Flow

Runtime flow saves register/stack context into a buffer, then `longjmp` restores it and makes the saved call return the requested value. `sigsetjmp` can record whether the signal mask should be restored.

## Dependencies

Dependencies are `<features.h>`, `<bits/setjmp.h>`, `and <bits/jmp_buf_tag.h>`.

## Integration Points

It integrates with exception-like C control transfers, signal-aware recovery code, libc unwinding internals, and code that depends on BSD `_setjmp` semantics.

## Risks

Risks include nonlocal jumps across invalid stack frames, skipped cleanup, C++ object lifetime hazards, and semantic surprise because `setjmp` is macro-defined to `_setjmp` here.

## Test and Build Signals

Signals are compile tests for C and POSIX forms plus runtime tests confirming return values and signal-mask behavior for `sigsetjmp` versus default `setjmp`.

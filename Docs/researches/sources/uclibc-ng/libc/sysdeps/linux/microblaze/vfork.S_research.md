# Research: sources/uclibc-ng/libc/sysdeps/linux/microblaze/vfork.S

## Purpose

This assembly file implements MicroBlaze `__vfork` and its public `vfork` alias using the Linux `vfork` syscall.

## Important APIs and Data Structures

Important symbols are `__vfork`, `weak alias vfork`, `DO_CALL(vfork`, `0)`, `and SYSCALL_ERROR_LABEL. The return register is r3`, `and the errno range check compares it against -4095`.

## Control Flow

The wrapper traps to the kernel with no user arguments, returns directly for successful parent/child return values, and on kernel error negates the result and returns `-1` through the delay-slot sequence.

## Dependencies

It depends on `sysdep.h`, `<bits/errno.h>`, `and the MicroBlaze syscall trap convention implemented by DO_CALL`.

## Integration Points

It supplies the process-creation primitive used by libc and applications on MicroBlaze, sharing semantics with fork/exec-oriented code paths.

## Risks

`vfork` shares parent state with the child until exec or exit, so wrapper stack/register behavior must be minimal. Any mismatch in errno handling can produce incorrect `errno` or return values.

## Test/Build Signals

Build signals are inclusion in `SSRC-y` and successful assembly. Runtime signals include `vfork`/`execve` smoke tests and failure-path errno checks.

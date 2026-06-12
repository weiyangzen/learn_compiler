# Research: sources/uclibc-ng/libc/sysdeps/linux/metag/vfork.S

## Purpose

This assembly file implements Meta `__vfork`/`vfork`, using the Linux `vfork` syscall while preserving the parent frame pointer around the special shared-address-space child creation path.

## Important APIs and Data Structures

Important symbols are `__vfork`, `weak alias vfork`, `PSEUDO_END`, `__NR_vfork`, `and the call to __syscall_error. It saves and restores A0FrP`, `uses D1RtP for the syscall number`, `invokes SWITCH #0x440001`, `and checks D0Re0` for kernel errno values.

## Control Flow

On entry it moves the frame pointer into `D0FrT`, loads the vfork syscall number, traps to the kernel, restores `A0FrP`, compares the returned value against `-4095`, returns on success, and calls `__syscall_error` on failure.

## Dependencies

It depends on `sysdep.h` for entry/end macros and on `<bits/errno.h>` plus `<asm/unistd.h>` for errno/syscall constants.

## Integration Points

The file supplies the public libc `vfork` symbol for Meta and participates in process-creation behavior used by `posix_spawn`, shell-like code, and direct applications.

## Risks

`vfork` is sensitive because parent and child share address space until exec or exit. Any extra stack use, register clobber, or frame-pointer mishandling can corrupt the suspended parent. The branch-to-error path must preserve the kernel errno value expected by uClibc.

## Test/Build Signals

Build signals are assembly of `vfork.S` through the Meta Makefile and alias visibility checks. Runtime signals include fork/exec smoke tests and invalid-resource cases that return `-1` with `errno` set.

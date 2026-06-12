# Research: sources/uclibc-ng/libc/sysdeps/linux/microblaze/clone.S

## Purpose

This file implements the MicroBlaze libc `clone` wrapper, including child-stack setup and invocation of the user-supplied thread function in the child.

## Important APIs and Data Structures

Important symbols are hidden `__clone`, `weak alias clone`, `L(thread_start)`, `and syscalls clone and exit. It receives fn`, `child_stack`, `flags`, `arg`, `ptid`, `tls`, `and ctid` in the MicroBlaze calling convention, then reshuffles them for the kernel syscall ABI.

## Control Flow

The wrapper validates non-null function and stack pointers, reserves child stack space, writes the function and argument on that stack, issues `SYS_ify(clone)` via `brki r14,8`, returns the child's PID in the parent, and in the child loads the saved function/argument, calls it, and exits with its return value.

## Dependencies

It depends on `sysdep.h`, `<bits/errno.h>`, `the MicroBlaze Linux syscall register ABI`, `and __syscall_error` for error handling.

## Integration Points

Thread libraries and applications using `clone(2)` integrate through this wrapper. It is also tied to TLS and TID pointer handling expected by Linux and uClibc threading code.

## Risks

Child-stack layout and argument shuffling are fragile. Null checks must report `EINVAL`; the child must call `exit` rather than return into the parent frame. TLS/ctid ordering must match the kernel ABI.

## Test/Build Signals

Build signals are assembly through `Makefile.arch` and alias export. Runtime signals are clone smoke tests, invalid pointer `EINVAL`, child function execution, and correct parent/child return values.

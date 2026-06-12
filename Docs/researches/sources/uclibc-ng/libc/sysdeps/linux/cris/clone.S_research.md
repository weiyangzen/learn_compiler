# Research: sources/uclibc-ng/libc/sysdeps/linux/cris/clone.S

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/cris/clone.S` implements CRIS-specific assembly entry points for `clone`. It preserves the calling convention, register save/restore rules, and syscall or startup handoff expected by the uClibc Linux port.

## Important APIs and Data Structures

Assembly/syscall entry macros expose `clone`.

Kernel syscall selectors referenced here include `SYS_ify(clone)`.

## Control Flow

The assembly validates the user function pointer, saves the callback and argument in registers or stack slots, rearranges arguments for the kernel `clone` syscall, and branches into a child-start path when the syscall returns zero. The child path calls the supplied function and then exits through the libc `_exit` target.

## Dependencies

Includes used by this file are `features.h`, `sys/syscall.h`, `sysdep.h`, `bits/errno.h`.

It depends on Linux syscall availability/signatures for `SYS_ify(clone)`.

As a CRIS sysdeps file, it depends on the CRIS register ABI, assembler syntax, and adjacent CRIS bits headers.

## Integration Points

The assembly object is linked into the CRIS libc/startup runtime and is called by generic libc code or by application startup paths.

## Risks

Register save/restore mistakes, stack alignment errors, or incorrect error-range checks can break the whole architecture port and are hard to diagnose from C tests alone.

Architecture-local constants must stay consistent with the compiler ABI and the Linux kernel port for that architecture.

## Test and Build Signals

Cross-build the CRIS uClibc port and inspect generated objects/start files for expected symbols.

Run architecture smoke tests for startup, syscall error propagation, setjmp/longjmp, clone/vfork, or the specific entry point implemented here.

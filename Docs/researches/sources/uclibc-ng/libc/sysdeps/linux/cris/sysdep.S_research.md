# Research: sources/uclibc-ng/libc/sysdeps/linux/cris/sysdep.S

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/cris/sysdep.S` implements CRIS-specific assembly entry points for `__syscall_error`. It preserves the calling convention, register save/restore rules, and syscall or startup handoff expected by the uClibc Linux port.

## Important APIs and Data Structures

Assembly/syscall entry macros expose `__syscall_error`.

## Control Flow

The assembly arranges registers according to the architecture syscall ABI, traps into the kernel, checks the returned error range, and either returns to the caller or branches to libc errno handling. Vfork-like paths preserve the narrow parent/child return convention.

## Dependencies

Includes used by this file are `features.h`, `sysdep.h`.

As a CRIS sysdeps file, it depends on the CRIS register ABI, assembler syntax, and adjacent CRIS bits headers.

## Integration Points

The assembly object is linked into the CRIS libc/startup runtime and is called by generic libc code or by application startup paths.

## Risks

Register save/restore mistakes, stack alignment errors, or incorrect error-range checks can break the whole architecture port and are hard to diagnose from C tests alone.

Architecture-local constants must stay consistent with the compiler ABI and the Linux kernel port for that architecture.

## Test and Build Signals

Cross-build the CRIS uClibc port and inspect generated objects/start files for expected symbols.

Run architecture smoke tests for startup, syscall error propagation, setjmp/longjmp, clone/vfork, or the specific entry point implemented here.

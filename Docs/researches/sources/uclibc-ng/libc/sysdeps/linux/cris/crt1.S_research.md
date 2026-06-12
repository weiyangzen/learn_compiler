# Research: sources/uclibc-ng/libc/sysdeps/linux/cris/crt1.S

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/cris/crt1.S` implements CRIS-specific assembly entry points for `crt1`. It preserves the calling convention, register save/restore rules, and syscall or startup handoff expected by the uClibc Linux port.

## Important APIs and Data Structures

The file is mostly declarative build or ABI glue; its significant API surface is the variables, targets, and preprocessor symbols consumed by neighboring sysdeps code.

## Control Flow

Startup assembly establishes the process entry or section prologue/epilogue fragments expected by the linker, then hands control to libc initialization or leaves markers consumed during final executable linking.

## Dependencies

Includes used by this file are `features.h`.

As a CRIS sysdeps file, it depends on the CRIS register ABI, assembler syntax, and adjacent CRIS bits headers.

## Integration Points

The assembly object is linked into the CRIS libc/startup runtime and is called by generic libc code or by application startup paths.

## Risks

Register save/restore mistakes, stack alignment errors, or incorrect error-range checks can break the whole architecture port and are hard to diagnose from C tests alone.

Architecture-local constants must stay consistent with the compiler ABI and the Linux kernel port for that architecture.

## Test and Build Signals

Cross-build the CRIS uClibc port and inspect generated objects/start files for expected symbols.

Run architecture smoke tests for startup, syscall error propagation, setjmp/longjmp, clone/vfork, or the specific entry point implemented here.

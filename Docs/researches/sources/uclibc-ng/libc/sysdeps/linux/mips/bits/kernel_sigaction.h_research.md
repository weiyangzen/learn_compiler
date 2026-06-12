# Research: sources/uclibc-ng/libc/sysdeps/linux/mips/bits/kernel_sigaction.h

## Purpose

This header defines mips signal ABI constants, structures, or helper macros used by uClibc signal handling.

## Important APIs and Data Structures

Macros: `_BITS_SIGACTION_STRUCT_H`, `HAVE_SA_RESTORER.; typedefs: none declared; structs: old_kernel_sigaction`.; function declarations: none declared

## Control Flow

There is no standalone flow. The preprocessor exposes signal numbers, `sigaction` layouts, sigcontext fields, signal-stack records, or frame structures used by C and assembly signal code.

## Dependencies

It depends on Linux signal UAPI values, architecture register layouts, and uClibc feature macros.

## Integration Points

It integrates public signal APIs, `sigaction.c`, debugger context helpers, and kernel signal-frame compatibility.

## Risks

Signal ABI drift is severe: wrong numbers, masks, or frame layouts can break handler delivery, signal return, and debugger unwinding.

## Test/Build Signals

Build signals are signal wrapper compilation and public header inclusion. Runtime signals include installing handlers, SA_SIGINFO context inspection, alternate stacks, and signal return.

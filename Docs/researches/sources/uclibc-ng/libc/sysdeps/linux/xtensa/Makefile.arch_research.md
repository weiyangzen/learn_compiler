# Research: sources/uclibc-ng/libc/sysdeps/linux/xtensa/Makefile.arch

## Purpose

Declares the Xtensa Linux sysdeps C and assembly sources that participate in the libc build.

## Important APIs/Data Structures

`CSRC-y` includes `brk.c`, `sigaction.c`, and `__syscall_error.c`; `SSRC-y` includes setjmp, clone, signal restorer, syscall, mmap, windowspill, longjmp, and vfork assembly. Conditional variables add `fork.c` when native threads are absent and context routines when `UCLIBC_HAS_CONTEXT_FUNCS` is enabled.

## Control Flow

Make expands feature-conditioned source lists, filters them through the outer rules, and builds only the enabled objects.

## Dependencies

Depends on uClibc configuration variables `UCLIBC_HAS_THREADS_NATIVE` and `UCLIBC_HAS_CONTEXT_FUNCS` plus the source files in the same directory.

## Integration Points

Integrates architecture-specific syscall, process, signal, and ucontext implementations with the generic libc build.

## Risks

Feature condition mistakes can create unresolved references, duplicate implementations, or missing public APIs for configurations that differ from the default.

## Test/Build Signals

Build signals include object generation for all listed `CSRC-y`/`SSRC-y` entries and config-matrix builds with context functions and native-thread toggles.

# Research: sources/uclibc-ng/libc/sysdeps/linux/metag/Makefile.arch

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/metag/Makefile.arch` enumerates the C and assembly sources that participate in the `metag` libc sysdeps build. The file has 12 source lines and belongs to work item `group_007341`.

## Important APIs and Data Structures

This file is intentionally small and contributes its ABI surface through its filename/placement and linker or include-time role rather than many local declarations.

## Control Flow

There is no runtime control flow. Build-time flow is controlled by source-list assignments: `CSRC-y := brk.c syscall.c metag.c __syscall_error.c`, `SSRC-y := _longjmp.S clone.S setjmp.S vfork.S`, `SSRC-$(UCLIBC_HAS_THREADS_NATIVE) += libc-metag_load_tp.S`.

## Dependencies

It also depends on the `metag` Linux kernel ABI, the uClibc generic headers/rules that include this arch fragment, and the compiler/assembler understanding of `metag` register names and calling conventions.

## Integration Points

This file is included by `sources/uclibc-ng/libc/sysdeps/linux/metag/Makefile` and is the main integration point between the `metag` sysdeps sources and the uClibc top-level build graph. selected by `metag/Makefile.arch`, which builds brk, syscall/metag helpers, syscall error handling, setjmp/longjmp, clone, vfork, and optional thread-pointer loading.

## Risks

Incorrect source-list conditions can omit required low-level objects or build optional APIs without their configuration guards.

## Test and Build Signals

Build signal: configure uClibc for `metag` and compile the sysdeps directory so assembler syntax, include paths, and aliases are checked.

# Research: sources/uclibc-ng/libc/sysdeps/linux/i386/Makefile.arch

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/i386/Makefile.arch` declares the architecture-specific C and assembly objects that participate in the uClibc Linux sysdeps build for this architecture. It is scoped to the `i386` Linux ABI in this source set.

## Important APIs and Data Structures

Build variables and targets include `CSRC-y := brk.c __syscall_error.c sigaction.c`, `SSRC-y := __longjmp.S bsd-_setjmp.S bsd-setjmp.S clone.S mmap.S mmap64.S \`, `SSRC-$(UCLIBC_HAS_ADVANCED_REALTIME) += posix_fadvise64.S`, `SSRC-$(UCLIBC_HAS_CONTEXT_FUNCS) += makecontext.S setcontext.S getcontext.S swapcontext.S`.

## Control Flow

There is no executable runtime control flow. During the build, make expands `CSRC-y` and `SSRC-y`, then conditionally appends optional assembly files when `UCLIBC_HAS_ADVANCED_REALTIME` or `UCLIBC_HAS_CONTEXT_FUNCS` is enabled.

## Dependencies

The file has no direct `#include` lines in this source, so its dependencies are the assembler or compiler context that includes it, the architecture ABI, and the surrounding uClibc build rules.

## Integration Points

It integrates the `i386` sysdeps directory with the common uClibc build, deciding which C and assembly files become libc objects for that architecture.

## Risks

The main risks are source-list drift and option gating errors: omitting one object breaks exported APIs, while adding an object under the wrong configuration can fail cross builds or expose unsupported symbols.

## Test and Build Signals

Useful signals are cross-building uClibc for `i386`; checking that `make` expands the expected `CSRC-y` and `SSRC-y` object lists.

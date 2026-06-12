# Research: sources/uclibc-ng/libc/sysdeps/linux/microblaze/Makefile.arch

## Purpose

This architecture makefile fragment selects the microblaze Linux sysdeps C and assembly sources that are compiled into uClibc.

## Important APIs and Data Structures

Important build variables include `CSRC-y`, `SSRC-y`, `conditional CSRC-$(...)/SSRC-$(...)`, `ASFLAGS-*`, `and ARCH_HEADERS` where present. The listed C entries are __syscall_error.c; assembly entries are setjmp.S __longjmp.S vfork.S clone.S.

## Control Flow

The top-level arch make includes this fragment after `Rules.mak`; make expands unconditional and configuration-gated source variables, then `Makerules` turns them into object build rules.

## Dependencies

It depends on the uClibc build system, configuration symbols such as `UCLIBC_LINUX_SPECIFIC`, `UCLIBC_HAS_ADVANCED_REALTIME`, `and UCLIBC_HAS_CONTEXT_FUNCS`, and the source files named in the variables.

## Integration Points

This file is the integration point between the generic libc build and the microblaze sysdeps directory. Adding or removing a low-level syscall, context, or startup source usually requires updating this list.

## Risks

The main risk is configuration skew: a source omitted here will never be built, while a source added without matching feature guards can fail configurations that lack required syscalls or headers.

## Test/Build Signals

Build signals are `make` object lists for the microblaze target, absence of missing-object link errors, and configuration matrix builds that toggle the conditional source variables.

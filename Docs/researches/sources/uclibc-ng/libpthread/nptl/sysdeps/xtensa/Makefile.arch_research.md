# Research: sources/uclibc-ng/libpthread/nptl/sysdeps/xtensa/Makefile.arch

## Purpose

`Makefile.arch` wires Xtensa-specific NPTL source files into the uClibc-ng build and generates TLS descriptor constants.

## Important APIs/Data Structures

Important variables are `ASFLAGS-dl-tlsdesc.S`, `ASFLAGS-pthread_spin_lock.S`, `ASFLAGS-pthread_spin_trylock.S`, `libc_arch_a_CSRC`, `libc_arch_a_SSRC`, `libpthread-generated-y`, and `pregen-headers-$(UCLIBC_HAS_THREADS_NATIVE)`. The generated artifact is `tlsdesc.h` from `tlsdesc.sym`.

## Control Flow

The build adds Xtensa TLS C and assembly sources to libc, compiles `gen_tlsdesc.c` to assembly, runs the mangle `sed` pipeline over it, and emits `tlsdesc.h`. Spinlock assembly receives libpthread flags while TLS descriptor assembly is marked outside libc.

## Dependencies

It depends on the top-level uClibc make variables, `gen-as-const.awk`, `PTHREAD_GENERATE_MANGLE`, the Xtensa sysdeps directory, and the `headers` order-only target.

## Integration Points

This file integrates Xtensa TLS and spinlock code with libc and libpthread archive/shared-object builds, and exposes generated TLS descriptor constants to assembly that needs structure offsets.

## Risks

Risks are stale generated headers, wrong `NOT_IN_libc`/`IS_IN_libpthread` flags for assembly, or missing `UCLIBC_HAS_THREADS_NATIVE` gating. A failed `tlsdesc.h` generation removes the file and intentionally fails the build.

## Test/Build Signals

Signals are the presence of `libpthread/nptl/sysdeps/xtensa/tlsdesc.h`, successful Xtensa libc/libpthread builds, and assembly compilation of `libc-dl-tlsdesc.S` plus the spinlock sources.

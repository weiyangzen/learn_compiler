# Research: sources/valgrind/memcheck/tests/x86-freebsd/Makefile.am

## Purpose

`x86-freebsd/Makefile.am` defines the automake build and distribution metadata for x86 FreeBSD-specific Memcheck tests.

## Important APIs/Data Structures

Important automake variables include `dist_noinst_SCRIPTS`, `EXTRA_DIST`, `check_PROGRAMS`, `AM_CFLAGS`, `AM_CXXFLAGS`, `AM_CCASFLAGS`, and per-program CFLAGS for `posix_fallocate`, `posix_fadvise`, and `reallocarray`.

## Control Flow

Automake includes the shared `Makefile.tool-tests.am`, distributes filter scripts and expected `.vgtest`/`.stderr.exp` files, builds four test programs, and adds `@FLAG_M32@` to C/C++/assembly compilation. Per-test flags suppress warnings relevant to intentionally uninitialized or oversized allocation arguments.

## Dependencies

It depends on top-level Valgrind test automake infrastructure, configure substitutions such as `@FLAG_M32@`, `@FLAG_W_NO_UNINITIALIZED@`, and `@FLAG_W_ALLOC_SIZE_LARGER_THAN@`, and the listed local test sources.

## Integration Points

The file wires `posix_fadvise.c`, `posix_fallocate.c`, `reallocarray.c`, and `scalar_arg_check.c` into the Memcheck test suite and ensures their filters/expected outputs are distributed.

## Risks

Omitting warning suppressions may break `make check` under strict compilers because several tests intentionally pass uninitialized values. Missing `@FLAG_M32@` would test the wrong ABI for this x86 subset.

## Test/Build Signals

Build signals are successful construction of all `check_PROGRAMS` in 32-bit mode. Test signals are the associated `.vgtest` cases running with matching filtered stderr.

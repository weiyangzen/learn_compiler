# Research: sources/newlib-cygwin/newlib/libc/machine/spu/acinclude.m4

## Purpose
Supplies local autoconf logic for the SPU machine directory, primarily deciding whether effective-address support should be enabled for the build.

## Important APIs/Data Structures
Important configure macros and conditionals include `AC_CACHE_CHECK`, `AC_PREPROC_IFELSE`, `AC_LANG_PROGRAM`, `AM_CONDITIONAL`, `HAVE_SPU_EA`. The key generated build signal is `HAVE_SPU_EA`.

## Control Flow
During configure generation, the macro body probes target/toolchain capabilities, records whether EA support is available, and exposes that result to automake conditionals used by `Makefile.inc`.

## Dependencies
Depends on autoconf, automake conditional handling, target compiler feature tests, and the SPU EA headers/intrinsics expected by the optional sources.

## Integration Points
Integrates configure-time feature detection with the SPU source list so EA files are built only when their address-space and cache operations are supported.

## Risks
The risk is a false positive or false negative configure result: a false positive breaks compilation, while a false negative drops EA allocation, memory, I/O, and profiling support from libc.

## Test/Build Signals
Build signals are regenerated `configure`/make fragments that define the expected conditional and correctly include or exclude EA source files.

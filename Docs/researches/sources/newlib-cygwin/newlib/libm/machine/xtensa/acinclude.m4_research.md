# Research: sources/newlib-cygwin/newlib/libm/machine/xtensa/acinclude.m4

## Purpose
Adds an autoconf probe that detects whether the Xtensa target header reports `XCHAL_HAVE_FP_SQRT`.

## Important APIs/Data Structures
Important configure symbols are `newlib_cv_xchal_have_fp_sqrt` and `XTENSA_XCHAL_HAVE_FP_SQRT`; this is m4/build logic, not C runtime code.

## Control Flow
The macro preprocesses a small program including the Xtensa core ISA header, errors out when `XCHAL_HAVE_FP_SQRT` is false, caches yes/no, then defines an Automake conditional.

## Dependencies
Depends on the relative Xtensa core ISA include path shown in the source and on autoconf/automake macros `AC_CACHE_CHECK`, `AC_PREPROC_IFELSE`, `AC_LANG_PROGRAM`, and `AM_CONDITIONAL`.

## Integration Points
Feeds `Makefile.inc`, where the conditional controls whether `ef_sqrt.c` joins the libm source list.

## Risks
The probe uses a relative include before target includes exist, so path changes can break configuration. A stale cache value can select the wrong sqrt source for a core variant.

## Test/Build Signals
Configure signal is a cached yes/no result and a generated make conditional. Build validation should cover both cores with and without `XCHAL_HAVE_FP_SQRT`.

## Source Notes
The listed source has 12 lines. Local includes: `../machine/xtensa/include/xtensa/config/core-isa.h`. Local exported/defined functions detected: None visible in this file..


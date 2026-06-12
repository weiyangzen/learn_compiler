# Research: sources/newlib-cygwin/config/glibc21.m4

## Purpose

`glibc21.m4` detects whether the target C library is GNU libc 2.1 or newer. Gettext runtime support uses this to select libc behavior and compatibility paths.

## Important APIs and Data Structures

- `jm_GLIBC21` is the sole macro.
- `ac_cv_gnu_library_2_1` caches the preprocessor result.
- `GLIBC21` is substituted with `yes` or `no`.

## Control Flow

The macro runs `AC_EGREP_CPP` over a small program that includes `<features.h>`. It emits a sentinel only when `__GNU_LIBRARY__` is defined and the glibc major/minor version is at least 2.1. The cached result is copied into `GLIBC21` and exported through `AC_SUBST`.

## Dependencies

The probe depends on the C preprocessor, `<features.h>`, and Autoconf cache/substitution support. It is usually required by gettext setup code such as `AM_INTL_SUBDIR`.

## Integration Points

`GLIBC21` becomes a Makefile/configure-time variable available to gettext-related build logic. It also acts as a feature summary for packages that need to distinguish older GNU libc behavior from modern glibc behavior.

## Risks

The test only identifies GNU libc through preprocessor macros; libc compatibility layers that emulate glibc without matching these macros will be reported as `no`. Because it is a cached configure result, stale cache files can preserve an incorrect C library classification across host changes.

## Test and Build Signals

Configure output should include the cached check for GNU C Library 2.1 or newer. A correct native Linux/glibc build should normally report `GLIBC21=yes`, while non-glibc targets should report `no` without failing configuration.

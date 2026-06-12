# Research: sources/newlib-cygwin/newlib/libc/machine/sh/acinclude.m4

## Purpose
Detects whether the SH machine build targets SH5/SH64 and exposes an automake conditional.

## Important APIs/data structures
Defines cache variable `newlib_cv_sh64` and automake conditional `SH64`.

## Control flow
When `machine_dir` is `sh`, configure preprocesses a test program requiring `__SH5__`. Success sets `newlib_cv_sh64=yes`; failure sets it to no. `AM_CONDITIONAL` maps that result to `SH64`.

## Dependencies
Depends on autoconf, the target preprocessor, `machine_dir`, and compiler-defined `__SH5__`.

## Integration points
Controls conditional source inclusion in `sh/Makefile.inc`.

## Risks
Compiler macro mismatches can misclassify SH64 support and change the source list.

## Test/build signals
Configure logs should show the SH5 cache check. SH5 toolchains should set `SH64`; non-SH5 SH toolchains should not.

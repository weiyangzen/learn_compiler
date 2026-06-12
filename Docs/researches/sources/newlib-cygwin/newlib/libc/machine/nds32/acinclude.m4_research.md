# Research: sources/newlib-cygwin/newlib/libc/machine/nds32/acinclude.m4

## Purpose

`acinclude.m4` adds NDS32 configure-time detection for the AndeStar ISA V3M variant.

## Important APIs and Data Structures

The important configure variables are `newlib_cv_nds32_isa_v3m` and the automake conditional `IS_NDS32_ISA_V3M`. Detection uses `AC_CACHE_CHECK`, `AC_PREPROC_IFELSE`, and the compiler macro `__NDS32_ISA_V3M__`.

## Control Flow

When `machine_dir` is `nds32`, configure preprocesses a test program that errors out if `__NDS32_ISA_V3M__` is defined. The result is cached as yes or no, then exposed as an automake conditional.

## Dependencies

It depends on autoconf, automake, the configured NDS32 compiler, and the compiler defining `__NDS32_ISA_V3M__` accurately.

## Integration Points

The NDS32 `Makefile.inc` consumes `IS_NDS32_ISA_V3M` to decide whether to build machine `memcpy.S` and `memset.S`.

## Risks

Mis-detection selects the wrong memory routine set for V3M. Cached configure values can also persist after changing compiler flags unless the build directory is refreshed.

## Test and Build Signals

Build signals are `configure` output showing the V3M check and generated makefiles with the expected conditional branch. A V3M build should omit NDS32 machine `memcpy.S` and `memset.S`.

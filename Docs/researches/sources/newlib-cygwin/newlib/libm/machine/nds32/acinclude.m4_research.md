# Research: sources/newlib-cygwin/newlib/libm/machine/nds32/acinclude.m4

## Purpose

This configure fragment detects NDS32 single- and double-precision FPU extension support for Newlib's machine libm build.

## Important APIs/Data Structures

- Cache variables: `newlib_cv_nds32_fpu_sp` and `newlib_cv_nds32_fpu_dp`.
- Preprocessor feature macros tested: `__NDS32_EXT_FPU_SP__` and `__NDS32_EXT_FPU_DP__`.
- Automake conditionals: `HAS_NDS32_FPU_SP` and `HAS_NDS32_FPU_DP`.

## Control Flow

When `libm_machine_dir` is `nds32`, the fragment runs preprocessor checks that intentionally trigger an error when a feature macro is defined; the error path records feature presence. It then exports automake conditionals for `Makefile.inc`.

## Dependencies

It depends on Autoconf macros such as `AC_CACHE_CHECK`, `AC_PREPROC_IFELSE`, `AC_LANG_PROGRAM`, and `AM_CONDITIONAL`.

## Integration Points

The NDS32 `Makefile.inc` consumes these conditionals to include hardware sqrt wrappers only for supported FPU variants.

## Risks

The inverted preprocessor-error detection is easy to misread. If compiler predefined macros change names or semantics, configure can silently select the wrong assembly files.

## Test/Build Signals

Build signals include configure logs showing correct SP/DP cache values and generated makefiles with matching `HAS_NDS32_FPU_*` conditionals.

# Research: sources/uclibc-ng/libm/arc/fenv_private.h

## Purpose
Provides generic-style optimized fenv helper macros for ARC libm internals, with defaults that call public fenv APIs and scoped rounding cleanup helpers.

## Important APIs/Data Structures
Defines default inline helpers for `libc_feholdexcept`, `libc_fesetround`, `libc_feholdexcept_setround`, `libc_fesetenv`, `libc_feupdateenv`, `libc_feupdateenv_test`, scoped `*_ctx` helpers, and `SET_RESTORE_ROUND*` macros. It includes `get-rounding-mode.h` and sets `HAVE_RM_CTX` to 0 unless an architecture override defines it first.

## Control Flow
Default helpers call public fenv functions. Context helpers compare requested rounding against `get_rounding_mode`, save environment only when needed, use cleanup attributes to restore mode/environment at lexical scope exit, and provide no-exception variants that discard flags by restoring a saved environment.

## Dependencies
Depends on `<fenv.h>`, `get-rounding-mode.h`, compiler `cleanup` attributes, `__always_inline`, `unlikely`, boolean `updated_status` in `struct rm_ctx`, and public fenv APIs provided by ARC fenv source files.

## Integration Points
Used by ARC libm math routines and selected ARC fenv functions to share internal rounding/exception patterns. It forms the generic fallback pattern mirrored by more specialized architecture headers.

## Risks
Because this header defines many macros conditionally, include order matters if an architecture wants to override helpers. Cleanup-attribute scoped restoration requires compatible compilers and correctly scoped `struct rm_ctx` variables.

## Test/Build Signals
Build signals include successful macro expansion in math sources using `SET_RESTORE_ROUND*`. Runtime signals include rounding mode restoration on all exits from a lexical block and correct preservation or discarding of exceptions depending on the macro variant.

# Research: sources/uclibc-ng/libiconv/m4/iconv.m4

## Purpose
Provides Autoconf macros from gettext for detecting a usable `iconv` implementation and the correct declaration shape for `iconv()`.

## Important APIs/Data Structures
Defines `AM_ICONV_LINK`, helper `gl_iconv_AC_DEFUN`, and public `AM_ICONV`. It caches `am_cv_func_iconv`, `am_cv_lib_iconv`, `am_cv_func_iconv_works`, and `am_cv_proto_iconv`, substitutes `LIBICONV`/`LTLIBICONV`, and defines `HAVE_ICONV` and `ICONV_CONST` when appropriate.

## Control Flow
The macro first tries linking iconv from libc, then with `$LIBICONV`. If found, it optionally runs behavioral tests for known AIX, Solaris, and HP-UX iconv bugs, falling back to host-based guesses while cross-compiling. `AM_ICONV` then compiles a prototype test to decide whether the input buffer parameter is `const`.

## Dependencies
Depends on Autoconf primitives such as `AC_DEFUN`, `AC_REQUIRE`, `AC_TRY_LINK`, `AC_TRY_RUN`, `AC_TRY_COMPILE`, `AC_CACHE_CHECK`, `AC_DEFINE`, and `AC_SUBST`, plus `<iconv.h>` in test programs.

## Integration Points
Used by configure scripts that need to discover iconv availability before building consumers. In this subtree it complements the in-tree libiconv implementation by allowing external configure logic to detect system or standalone iconv.

## Risks
Cross-compilation uses guesses for workability, which can hide platform-specific iconv bugs. The commented-out `INCICONV` append may affect detection when a prefixed GNU libiconv is desired. Legacy `AC_TRY_*` macros may warn on newer Autoconf versions.

## Test/Build Signals
Build/configure signals include generated `HAVE_ICONV`, substituted `LIBICONV`, and `ICONV_CONST` matching the target declaration. Behavioral configure tests should fail for invalid conversions and find EUC-JP to UTF-8 support where expected.

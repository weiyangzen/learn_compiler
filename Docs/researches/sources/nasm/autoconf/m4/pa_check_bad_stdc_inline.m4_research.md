# Research: sources/nasm/autoconf/m4/pa_check_bad_stdc_inline.m4

## Purpose
Checks whether the compiler supports C99 external inline semantics cleanly; falls back to GNU89 inline mode when needed.

## Important APIs/data structures
Defines `PA_CHECK_BAD_STDC_INLINE`.

## Control flow
Compiles a test that rejects GNU inline mode and defines an `inline` function. On success it defines `HAVE_STDC_INLINE`; on failure it tries to add `-fgnu89-inline`.

## Dependencies
Uses `AC_COMPILE_IFELSE`, `AC_DEFINE`, and `PA_ADD_CFLAGS`.

## Integration points
Called after warning flags in `configure.ac` because inline behavior can interact with `-Wmissing-prototypes`.

## Risks
Compilers with unusual inline semantics may pass the compile test but still differ at link time.

## Test/build signals
Config logs should indicate C99 external inline support or accepted `-fgnu89-inline`; full build catches link-time inline mismatches.

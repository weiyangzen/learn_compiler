# Research: sources/nasm/autoconf/m4/pa_func_snprintf.m4

## Purpose
Finds a usable `snprintf` implementation, including alternate `_snprintf`.

## Important APIs/data structures
Defines `PA_FUNC_SNPRINTF`; cache variable is `pa_cv_func_snprintf`.

## Control flow
Links a test program against `snprintf` candidates, chooses the first success, defines `HAVE_SNPRINTF`, and maps `snprintf` to the alternate function name if needed.

## Dependencies
Uses `AC_CACHE_CHECK`, `AC_LINK_IFELSE`, and default includes.

## Integration points
Called by `configure.ac` to select libc or fallback formatting behavior.

## Risks
The probe checks availability and basic return use but not full C99 truncation semantics.

## Test/build signals
Config headers should define `HAVE_SNPRINTF` or leave NASM fallback code active. Formatting tests should cover truncation and return values.

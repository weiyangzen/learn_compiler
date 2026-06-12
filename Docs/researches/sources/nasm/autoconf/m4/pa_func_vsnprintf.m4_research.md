# Research: sources/nasm/autoconf/m4/pa_func_vsnprintf.m4

## Purpose
Finds a usable `vsnprintf` implementation, including alternate `_vsnprintf`.

## Important APIs/data structures
Defines `PA_FUNC_VSNPRINTF`; cache variable is `pa_cv_func_vsnprintf`.

## Control flow
Links a test program that passes a `va_list` through a helper, chooses the first candidate that links, defines `HAVE_VSNPRINTF`, and maps `vsnprintf` to an alternate name if required.

## Dependencies
Uses Autoconf link tests, default includes, and `<stdarg.h>` in the test source.

## Integration points
Used by configure to select diagnostics and formatting implementation paths.

## Risks
Availability does not guarantee identical truncation behavior across platforms, especially older underscore variants.

## Test/build signals
Config headers should expose the selected function. Runtime formatting tests should validate truncation and variadic formatting correctness.

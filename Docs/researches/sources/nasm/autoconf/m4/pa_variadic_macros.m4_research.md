# Research: sources/nasm/autoconf/m4/pa_variadic_macros.m4

## Purpose
Detects compiler support for C99 variadic macros and the GNU comma-swallowing extension.

## Important APIs/data structures
Defines `PA_VARIADIC_MACROS`. May define `HAVE_VARIADIC_MACROS` and `HAVE_VARADIC_MACROS_COMMA_HACK` in config output.

## Control flow
Links a test using `#define myprintf(f, ...) printf(f, __VA_ARGS__)`. If successful, runs a second link test using `printf(f, ## __VA_ARGS__)` with no variadic arguments.

## Dependencies
Uses Autoconf cache and link macros.

## Integration points
Called by `configure.ac`; NASM headers can conditionally use variadic macro forms.

## Risks
The macro name `VARADIC` is misspelled in the comma-hack define and must remain consistent with consumers. Link testing is stronger than compile-only testing.

## Test/build signals
Config headers should expose variadic macro support on modern compilers, and code guarded by these macros should compile.

# Research: sources/nasm/autoconf/m4/pa_libext.m4

## Purpose
Determines the library archive extension based on object-file extension.

## Important APIs/data structures
Defines `PA_LIBEXT` and substitutes `LIBEXT`.

## Control flow
If `LIBEXT` is unset, chooses `lib` when `OBJEXT` is `obj`, otherwise `a`. Reports and substitutes the result.

## Dependencies
Uses Autoconf messaging and `AC_SUBST`; depends on `OBJEXT` being known.

## Integration points
Called by `configure.ac` so generated Makefiles can name static libraries correctly on Unix and Windows-like toolchains.

## Risks
Object extension alone may not identify every archive format, but it covers NASM's expected toolchains.

## Test/build signals
Configure output should show the selected library suffix, and make rules should produce archives with that extension.

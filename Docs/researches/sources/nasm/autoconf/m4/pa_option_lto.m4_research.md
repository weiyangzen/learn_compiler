# Research: sources/nasm/autoconf/m4/pa_option_lto.m4

## Purpose
Implements optional link-time optimization support.

## Important APIs/data structures
Defines `PA_OPTION_LTO(default)`.

## Control flow
Declares ordering before `AC_PROG_AR`/`AC_PROG_RANLIB`, parses `--enable-lto`/`--disable-lto` based on the default, tries LTO-related flags, and for GNU compilers prefers `gcc-ar` and `gcc-ranlib`.

## Dependencies
Uses `PA_ARG_BOOL`, `PA_FIND_FLAGS`, and `AC_CHECK_TOOL`.

## Integration points
Called by `configure.ac` after GC support, before sanitizer and final warnings.

## Risks
LTO needs compatible compiler, archiver, ranlib, and linker plugin behavior. Partial flag success can still fail at archive/link time.

## Test/build signals
Configure with `--enable-lto` followed by full `make` is required; archive creation should use compatible tools on GNU compilers.

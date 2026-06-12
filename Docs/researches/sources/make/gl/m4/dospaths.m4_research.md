# Research: sources/make/gl/m4/dospaths.m4

## Purpose
Defines an Autoconf macro that detects DOS-style pathname semantics and emits `HAVE_DOS_PATHS`.

## Important APIs/data structures
Exports `pds_AC_DOS_PATHS`, which caches `ac_cv_dos_paths` and defines `HAVE_DOS_PATHS` when compiling for Windows, MS-DOS, EMX, MSYS, or Cygwin-like environments.

## Control flow
The macro compiles a small program that deliberately fails preprocessing unless a DOS/Windows/OS2 macro is present.  A successful compile means DOS-style paths are assumed.

## Dependencies
Requires Autoconf compile tests and compiler predefined platform macros.

## Integration points
Feeds pathname parsing conditionals in GNU Make when used by configure logic or local gnulib macros.

## Risks
Compiler predefined macros may not exactly match runtime filesystem behavior, especially for compatibility layers.  The macro is conservative around path syntax but cannot validate actual drive/backslash behavior.

## Test/build signals
Configure cache output for `ac_cv_dos_paths` and generated `HAVE_DOS_PATHS` in `config.h` are the relevant signals.  Path parsing tests on Windows/MS-DOS-like systems validate behavior.

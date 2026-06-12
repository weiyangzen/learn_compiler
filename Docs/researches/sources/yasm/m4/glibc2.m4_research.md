# Research: sources/yasm/m4/glibc2.m4

## Purpose
Detects GNU C Library version 2 or newer.

## Important APIs/Data Structures
Defines `gt_GLIBC2` and substitutes `GLIBC2`.

## Control Flow
Preprocessor check includes `features.h`, looks for `__GNU_LIBRARY__` and `__GLIBC__ >= 2`, caches the result, and exports it.

## Dependencies
Autoconf preprocessor checks and glibc feature macros.

## Integration Points
Integrates gettext portability decisions with libc version knowledge.

## Risks
Risk is libc compatibility layers defining similar macros unexpectedly.

## Test/Build Signals
Signal is configure cache `ac_cv_gnu_library_2`.

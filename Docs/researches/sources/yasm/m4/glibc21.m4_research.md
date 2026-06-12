# Research: sources/yasm/m4/glibc21.m4

## Purpose
Detects GNU C Library version 2.1 or newer.

## Important APIs/Data Structures
Defines `gl_GLIBC21` and substitutes `GLIBC21`.

## Control Flow
Preprocessor check includes `features.h` and tests major/minor glibc macros, then caches and substitutes the answer.

## Dependencies
Autoconf preprocessor checks and glibc feature macros.

## Integration Points
Integrates gettext/iconv portability paths that care about glibc 2.1 behavior.

## Risks
Risk is misclassification on non-glibc systems or compatibility environments.

## Test/Build Signals
Signal is configure cache `ac_cv_gnu_library_2_1`.

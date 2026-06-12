# Research: sources/yasm/m4/longlong.m4

## Purpose
Checks whether signed `long long` arithmetic works.

## Important APIs/Data Structures
Defines `gl_AC_TYPE_LONG_LONG` and `HAVE_LONG_LONG`.

## Control Flow
Links code that declares and manipulates `long long`, including shifts/division/modulo, then defines availability.

## Dependencies
Autoconf link checks and compiler support.

## Integration Points
Integrates integer portability macros needing 64-bit fallback types.

## Risks
Risk is old compilers with partial `long long` support.

## Test/Build Signals
Signal is configure cache `ac_cv_type_long_long`.

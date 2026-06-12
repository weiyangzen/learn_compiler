# Research: sources/yasm/m4/ulonglong.m4

## Purpose
Checks whether unsigned `long long` arithmetic works.

## Important APIs/Data Structures
Defines `gl_AC_TYPE_UNSIGNED_LONG_LONG` and `HAVE_UNSIGNED_LONG_LONG`.

## Control Flow
Links code using shifts, division, and modulo on `unsigned long long`, then defines availability.

## Dependencies
Autoconf link checks and compiler support.

## Integration Points
Integrates with `uintmax_t` fallback selection.

## Risks
Risk is compilers that parse but miscompile extended integer arithmetic.

## Test/Build Signals
Signal is configure cache `ac_cv_type_unsigned_long_long`.

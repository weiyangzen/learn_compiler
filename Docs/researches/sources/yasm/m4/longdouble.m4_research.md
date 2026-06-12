# Research: sources/yasm/m4/longdouble.m4

## Purpose
Checks whether the compiler supports `long double`.

## Important APIs/Data Structures
Defines `gt_TYPE_LONGDOUBLE` and `HAVE_LONG_DOUBLE`.

## Control Flow
Compiles a small declaration/use of `long double` and defines availability when supported.

## Dependencies
Autoconf compile checks and C compiler type support.

## Integration Points
Integrates gettext/printf portability with floating-point type knowledge.

## Risks
Risk is compiler accepting the type but runtime/ABI treating it the same as double, which this macro may not distinguish.

## Test/Build Signals
Signal is configure cache for long double support.

# Research: sources/uclibc-ng/libc/sysdeps/linux/xtensa/bits/mathdef.h

## Purpose

Provides Xtensa math constants and long-double capability declarations for `<math.h>`.

## Important APIs/Data Structures

Defines `FP_ILOGB0`, `FP_ILOGBNAN`, and `__NO_LONG_DOUBLE_MATH`, indicating long double math is not distinct from double for this port.

## Control Flow

No runtime control flow; feature macros influence what math declarations are exposed.

## Dependencies

Depends on inclusion through `<math.h>` and the Xtensa floating-point ABI.

## Integration Points

Integrated with libm/libc math headers and application code using classification/error constants.

## Risks

A wrong long-double capability macro can expose unavailable symbols or produce ABI mismatches.

## Test/Build Signals

Signals are math header compile tests and link checks for long-double math symbols on Xtensa.

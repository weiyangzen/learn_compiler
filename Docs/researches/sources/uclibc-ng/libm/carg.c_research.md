# Research: sources/uclibc-ng/libm/carg.c

## Purpose

This file implements the double-precision complex argument function `carg`, returning the phase angle of a complex value.

## Important APIs and Data Structures

The exported API is `double carg(double complex z)`. It uses the C99 complex accessors `__real__` and `__imag__` and delegates quadrant handling to `atan2`.

## Control Flow

The function extracts the imaginary part as the first argument and the real part as the second argument, calls `atan2(__imag__ z, __real__ z)`, and returns that angle. `libm_hidden_def(carg)` publishes the internal libm alias.

## Dependencies

It depends on `<complex.h>` for `double complex`, `<math.h>` for `atan2`, and libm hidden-symbol macros from the build environment.

## Integration Points

`carg` integrates complex math with the real `atan2` implementation, so signed zeros, infinities, and NaNs follow the behavior of the real kernel and wrapper path.

## Risks

The main risk is preserving C99 edge semantics for signed zero and infinite coordinates. Any change to `atan2` behavior is visible through `carg` without this file changing.

## Test and Build Signals

Build signals are successful libm compilation with complex support and tests comparing `carg` across quadrants, signed-zero axes, infinities, and NaNs.

# Research: sources/newlib-cygwin/newlib/libm/machine/i386/f_exp.c

## Purpose

`sources/newlib-cygwin/newlib/libm/machine/i386/f_exp.c` implements the i386 x87 fast helper `_f_exp` for `double` exponential operations when hardware floating point is enabled.

## Important APIs/Data Structures

- Exported symbol: `_f_exp`.
- Input/return type family: `double`.
- Guard: GCC and/or `!defined(_SOFT_FLOAT)` depending on inline assembly needs.
- Main mechanism: uses x87 `fldl2e`, `frndint`, `f2xm1`, and `fscale` after `check_finite`; `-infinity` maps to 0 and other non-finite inputs return unchanged.

## Control Flow

The function enters only in hard-float builds, executes a compact x87 inline-assembly sequence, and returns the hardware result directly. Rounding helpers rely on the x87 control word; exp/pow helpers first screen finite values and then use x87 transcendental primitives.

## Dependencies

It depends on `<math.h>`, sometimes `<ieeefp.h>`, `f_math.h` for finite checks, and GCC-compatible inline assembly constraints.

## Integration Points

The file is included by i386 `Makefile.inc` as a machine-specific libm helper used by public math wrappers or direct fast symbols.

## Risks

The fast path intentionally has limited error handling, so IEEE corner cases, errno, and exception behavior must be checked against the expected i386 contract. Inline assembly constraints and x87 stack depth are common maintenance hazards.

## Test/Build Signals

Build signals include successful hard-float i386 compilation and correct omission in soft-float builds. Runtime tests should cover current rounding modes for rint/lrint families and special values for exp/pow helpers.

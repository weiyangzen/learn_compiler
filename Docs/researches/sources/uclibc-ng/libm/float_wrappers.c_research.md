# Research: sources/uclibc-ng/libm/float_wrappers.c

## Purpose

This file supplies many single-precision libm entry points by wrapping existing double or long-double functions when dedicated float implementations are not enabled.

## Important APIs and Data Structures

Important structures are wrapper macros `WRAPPER1`, `int_WRAPPER1`, `long_WRAPPER1`, and `long_long_WRAPPER1`, plus explicit implementations for functions needing pointer handling, complex handling, or different return types. APIs include `cargf`, `copysignf`, `fdimf`, `fmaf`, `fmaxf`, `fminf`, `frexpf`, `ldexpf`, `modff`, `nexttowardf`, `remquof`, `scalblnf`, and `scalbnf`, among others.

## Control Flow

Most wrappers cast float inputs to double, call the double implementation, and cast the result back to float. Special cases handle integer outputs, split mantissa/exponent outputs, complex arguments, and hidden aliases for functions such as `cosf` and `sinf`.

## Dependencies

It depends on `<features.h>`, `<math.h>`, `<complex.h>`, and the availability of the corresponding double/long-double libm functions in the same build.

## Integration Points

This file integrates ABI-level float symbols into libm and reduces duplicate source when the library chooses wrapper-based float support. Public callers link to these `*f` functions, while the numerical behavior mostly tracks double implementations plus final float rounding.

## Risks

Risks include double-rounding differences from native float kernels, pointer-output conversions in `frexpf` and `modff`, and ABI coverage gaps if a declared float symbol is not implemented or hidden correctly.

## Test and Build Signals

Signals are libm builds with wrapper mode enabled, symbol-table checks for expected `*f` exports, and float conformance tests that allow or flag wrapper-induced ulp differences.

# Research: sources/llvm-project/polly/lib/External/isl/isl_imath.h

## Purpose

`isl_imath.h` declares imath-specific helpers used by isl's integer abstraction layer.

## Important APIs and Data Structures

- Includes `<imath.h>` and `<gmp_compat.h>`.
- Declares `isl_imath_hash()`, fit checks for signed/unsigned long, add/sub multiply-by-unsigned helpers, and ceil/floor division-by-unsigned helpers.
- Uses imath `mp_int` and `uint32_t`.

## Control Flow

There is no executable control flow in the header. It provides prototypes for the implementations in `isl_imath.c`.

## Dependencies

The header depends on imath's public type declarations and the GMP compatibility layer used by isl's integer macros.

## Integration Points

It is included by integer abstraction code when imath is selected, allowing backend-neutral isl code to call imath-specific operations behind `isl_int` macros.

## Risks

Prototype drift between this header and `isl_imath.c` would break backend builds. The header exposes backend-specific types, so it should remain isolated to imath configuration paths.

## Test and Build Signals

Build signals are successful imath backend compilation and linkage. Runtime signals come from `isl_imath.c` arithmetic, conversion, division, and hash tests.

# Research: sources/uclibc-ng/libm/k_standardf.c

## Purpose

This file provides the float-facing standard error-dispatch helper by adapting the double helper result to `float`.

## Important APIs and Data Structures

The API is `float __kernel_standard_f(float x, float y, int type)` (as declared by the source). It relies on the double `__kernel_standard` implementation and float-to-double promotion.

## Control Flow

It forwards the float operands and type code to the double standard handler, converts the returned double to float, and returns it to float wrappers.

## Dependencies

It depends on `<math.h>`, `math_private.h`, and the double standard error machinery in `k_standard.c`.

## Integration Points

Float public wrappers use this helper to share errno/matherr policy with double wrappers while preserving float ABI return type.

## Risks

Risks include double-to-float conversion differences for exceptional return sentinels and type-code skew if float wrappers use codes not handled by the double helper.

## Test and Build Signals

Signals are float wrapper domain/range tests, errno checks, and symbol/link checks that float wrappers resolve the helper correctly.

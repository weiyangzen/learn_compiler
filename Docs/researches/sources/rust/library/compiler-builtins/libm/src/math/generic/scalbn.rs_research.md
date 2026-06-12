# Research: sources/rust/library/compiler-builtins/libm/src/math/generic/scalbn.rs

## Purpose

Provides generic exponent scaling by powers of two.

## Important APIs/Data Structures

`scalbn<F>`

## Control Flow

prescales for very large positive or negative exponents to avoid unrepresentable intermediate scale factors, has a special f16 path, then multiplies by the final constructed power of two

## Dependencies

Depends on `Float construction traits and integer casts`.

## Integration Points

used by exp, fma, sqrt, and public scalbn wrappers elsewhere

## Risks

overflow/underflow avoidance, f16 repeated prescaling, and double-rounding prevention are high-risk details

## Test/Build Signals

successful builds of exp/fma/sqrt consumers and scalbn tests elsewhere are the expected signals

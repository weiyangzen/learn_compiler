# Research: sources/rust/library/compiler-builtins/libm/src/math/erff.rs

## Purpose

Implements single-precision error function and complementary error function.

## Important APIs/Data Structures

`erff(x)`, `erfcf(x)`, helper `erfc1`, `erfc2`, and f32 coefficient tables.

## Control Flow

Classifies |x|, uses rational approximation for small inputs, erfc approximations near 1 and in asymptotic ranges, direct erfc logic to avoid cancellation, and sign-dependent final forms.

## Dependencies

Depends on `expf` and `fabsf`.

## Integration Points

Public f32 `erf`/`erfc` entries.

## Risks

Coefficient range selection, large-argument underflow, and direct erfc cancellation avoidance are sensitive.

## Test/Build Signals

No local tests; reference coverage should include small, near-one, large positive/negative, infinity, and NaN cases.

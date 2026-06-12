# Research: sources/newlib-cygwin/newlib/libm/machine/spu/headers/divf4.h

## Purpose

`divf4.h` implements the four-lane single-precision SPU division helper `_divf4`. It is a full-range vector quotient routine designed to work within SPU single-precision behavior rather than relying on a scalar library call.

## Important APIs/Data Structures

- Public inline: `vector float _divf4(vector float a, vector float b)`.
- Key vectors: `mant_a`, `mant_b`, reciprocal estimate `inv_b`, Newton results `q0`, `q1`, `q2`, exponent masks, and overflow/underflow selectors.
- Uses `si_frest` for divide-by-zero exception behavior, then `spu_re`, `spu_madd`, `spu_nmsub`, and exponent-field manipulation.

## Control Flow

The function first triggers the SPU reciprocal-estimate path on the divisor so zero-exponent divisors raise the expected FPSCR condition. It normalizes operands by forcing exponent bits to one, computes an approximate reciprocal and one Newton refinement, conditionally bumps the quotient by one ulp when the truncated estimate is low, reconstructs the exponent, and applies a multiplier to clamp underflow, overflow, and divide-by-zero outcomes.

## Dependencies

It depends on `<spu_intrinsics.h>` and SPU floating-point/FPSCR semantics. It has no local dependency on other libm headers.

## Integration Points

`_divf4` is a shared primitive for other SPU vector math, including rational approximations such as `expm1f4.h` and erfc support that need vector float division without scalarizing.

## Risks

The code is tightly coupled to SPU extended single precision, truncation rounding, and FPSCR exception behavior. Comments document non-IEEE cases: denorm/zero by denorm/zero has undefined result, denormal quotients become `+0`, and overflow is clamped to signed maximum rather than portable infinity semantics.

## Test/Build Signals

Build signals are successful SPU compilation with `si_frest` preserved by the optimizer. Runtime tests should cover normal quotients, divisor zero, denorm/zero operands, overflow, underflow, sign propagation, and one-ulp correction boundaries.

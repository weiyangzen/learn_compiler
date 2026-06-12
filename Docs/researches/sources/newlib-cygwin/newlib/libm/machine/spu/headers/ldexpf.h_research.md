# Research: sources/newlib-cygwin/newlib/libm/machine/spu/headers/ldexpf.h

## Purpose

`ldexpf.h` implements scalar float `_ldexpf`, computing `x * 2^exp` by editing the float exponent field without floating-point arithmetic.

## Important APIs/Data Structures

- Public inline: `float _ldexpf(float x, int exp)`.
- Uses exponent mask `0x7F800000`, zero and overflow masks, and promoted scalar vectors.
- Does not set floating-point exceptions by design.

## Control Flow

The function extracts `x`'s exponent, treats zero or denorm inputs as zero results, adds the requested exponent, detects underflow and overflow, merges the new exponent with the original mantissa, clears underflow results, ORs overflow results to maximum, and extracts lane 0.

## Dependencies

It depends on `<spu_intrinsics.h>` and `headers/vec_literal.h`.

## Integration Points

This is scalar float power-of-two scaling. `ldexpf4.h` delegates the vector form to `scalbnf4.h`.

## Risks

Because it avoids floating-point operations, standard exception flags are not raised. Denorm inputs and underflow results become zero, and overflow becomes a max-bit pattern rather than portable infinity semantics.

## Test/Build Signals

Runtime tests should cover normal scaling, zero, denorms, underflow, overflow, sign preservation, and absence of fenv side effects if that is part of the target contract.

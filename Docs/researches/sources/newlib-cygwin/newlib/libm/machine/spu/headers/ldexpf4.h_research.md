# Research: sources/newlib-cygwin/newlib/libm/machine/spu/headers/ldexpf4.h

## Purpose

`ldexpf4.h` implements vector float `_ldexpf4` as a direct wrapper around `_scalbnf4`.

## Important APIs/Data Structures

- Public inline: `vector float _ldexpf4(vector float x, vector signed int exp)`.
- Includes `scalbnf4.h`.
- The comment documents zero/underflow returns and overflow to `FLT_MAX`.

## Control Flow

The function performs no local bit manipulation; it immediately returns `_scalbnf4(x, exp)`.

## Dependencies

It depends on `<spu_intrinsics.h>` and `scalbnf4.h`, which supplies the actual vector scaling implementation.

## Integration Points

`expf4.h` uses `_ldexpf4` to scale its reduced exponential polynomial. Other vector float math can include it as the `ldexp`-style API while sharing `scalbnf4` behavior.

## Risks

All behavior is inherited from `_scalbnf4`; this wrapper's main risk is documentation/API drift if `scalbnf4` semantics change. It also inherits the no-floating-exception behavior described in the comment.

## Test/Build Signals

Build tests should verify `scalbnf4.h` is available. Runtime tests for this wrapper can mirror `_scalbnf4` cases: mixed-lane normal scaling, zero/denorm input, underflow, overflow, and sign preservation.

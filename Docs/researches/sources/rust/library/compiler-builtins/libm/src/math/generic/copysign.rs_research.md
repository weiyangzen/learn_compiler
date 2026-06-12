# Research: sources/rust/library/compiler-builtins/libm/src/math/generic/copysign.rs

## Purpose

Provides generic sign-bit transfer.

## Important APIs/Data Structures

`copysign<F>`

## Control Flow

clears `x` sign mask, copies the sign bit from `y`, and reconstructs the float without changing payload/magnitude bits

## Dependencies

Depends on `Float bit traits and `SIGN_MASK``.

## Integration Points

public `copysign*` wrappers

## Risks

NaN payload and sign preservation depends entirely on bit-level operations staying width-generic

## Test/Build Signals

wrapper tests in `math/copysign.rs` cover zeros, infinities, NaNs, and negative NaNs

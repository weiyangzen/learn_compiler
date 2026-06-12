# Research: sources/rust/library/compiler-builtins/libm/src/math/generic/fabs.rs

## Purpose

Provides generic absolute value.

## Important APIs/Data Structures

`fabs<F>`

## Control Flow

applies the inverse sign mask to the raw bits and reconstructs the float

## Dependencies

Depends on `Float bit traits and `SIGN_MASK``.

## Integration Points

public `fabs*` wrappers and wasm fallback paths

## Risks

canonical behavior for NaN sign must remain positive without altering payload unexpectedly

## Test/Build Signals

wrapper tests in `math/fabs.rs` cover signed zero, infinities, and NaN sign expectations

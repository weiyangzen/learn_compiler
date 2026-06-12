# Research: sources/rust/library/compiler-builtins/libm/src/math/nextafter.rs

## Purpose
Implements f64 `nextafter`, returning the next representable value after `x` in the direction of `y`.

## Important APIs/Data Structures
Public API is `nextafter(x: f64, y: f64) -> f64`. It works directly on u64 bit patterns.

## Control Flow
NaNs return `x + y`; identical bit patterns return `y`. Zero moves to the minimum subnormal with `y`'s sign. Other values increment or decrement the bit pattern depending on magnitude and sign. It then forces overflow or underflow side effects when appropriate.

## Dependencies
Uses `force_eval`.

## Integration Points
Exported by `mod.rs`; pairs with `nextafterf.rs`.

## Risks
Correctness depends on total ordering logic over sign/magnitude bits. Side-effect evaluation must remain volatile to preserve floating exception behavior.

## Test/Build Signals
No inline tests. Optional `assert_no_panic` is present.

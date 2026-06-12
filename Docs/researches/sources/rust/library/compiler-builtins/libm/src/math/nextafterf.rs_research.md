# Research: sources/rust/library/compiler-builtins/libm/src/math/nextafterf.rs

## Purpose
Implements f32 `nextafterf`.

## Important APIs/Data Structures
Public API is `nextafterf(x: f32, y: f32) -> f32`. It manipulates u32 float bit patterns.

## Control Flow
NaN inputs return `x + y`; equal bit patterns return `y`. Zero steps to the smallest signed subnormal toward `y`. Otherwise the bit pattern moves by one unit in the correct direction, then overflow/underflow side effects are forced if the result crosses those regions.

## Dependencies
Uses `force_eval`.

## Integration Points
Exported by `mod.rs`; f32 counterpart to `nextafter.rs`.

## Risks
The sign/magnitude comparison must distinguish crossing zero from moving within one sign. Exception side effects depend on volatile evaluation.

## Test/Build Signals
No inline tests. Optional `assert_no_panic` is present.

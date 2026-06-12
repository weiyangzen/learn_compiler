# Research: sources/rust/library/compiler-builtins/libm/src/math/lgammaf_r.rs

## Purpose
Implements f32 reentrant log-gamma with sign output.

## Important APIs/Data Structures
Public API is `lgammaf_r(x: f32) -> (f32, i32)`. Private `sin_pi` uses f64 intermediate angle reduction. Coefficient groups mirror the f64 implementation at f32 precision.

## Control Flow
Handles special/tiny/negative inputs first, applying reflection for negatives. Positive finite inputs route through near-1/2 polynomial approximations, recurrence over `[2,8)`, Stirling expansion for moderate large inputs, and a huge-input approximation.

## Dependencies
Uses `floorf`, `k_cosf`, `k_sinf`, `logf`, and `unchecked_div_isize`.

## Integration Points
Used by `lgammaf.rs`; exported by `mod.rs`.

## Risks
Sign near negative poles depends on accurate `sin_pi`; f32 thresholds are tight. The fallthrough-style recurrence has been manually translated into sequential `if` statements.

## Test/Build Signals
No inline tests. Optional `assert_no_panic` is present.

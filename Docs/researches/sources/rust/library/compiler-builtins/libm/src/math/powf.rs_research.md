# Research: sources/rust/library/compiler-builtins/libm/src/math/powf.rs

## Purpose
Implements f32 `powf(x, y)`.

## Important APIs/Data Structures
Public API is `powf(x: f32, y: f32) -> f32`. Constants mirror f64 `pow` at f32 precision. `core::cmp::Ordering` is used for infinity exponent handling by `|x|` relative to one.

## Control Flow
Handles zero exponent, one base, NaN, negative-base integer classification, special exponents, special bases, huge exponents, and normal log2/exp reconstruction. Normal path reduces `|x|`, computes split log2 pieces, multiplies by split `y`, checks overflow/underflow, reconstructs exponent, and applies sign.

## Dependencies
Uses `fabsf`, `scalbnf`, `sqrtf`, and `i!`.

## Integration Points
Exported by `mod.rs`; f32 counterpart to `pow.rs`.

## Risks
Single-precision threshold constants and bit masks are tight. Integer classification for negative bases must remain exact for all f32 exponents.

## Test/Build Signals
No inline tests in this file. Optional `assert_no_panic` is present.

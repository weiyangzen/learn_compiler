# Research: sources/rust/library/compiler-builtins/libm/src/math/pow.rs

## Purpose
Implements f64 `pow(x, y)` with fdlibm special-case handling and log2/exp reconstruction.

## Important APIs/Data Structures
Public API is `pow(x: f64, y: f64) -> f64`. Constants `BP`, `DP_H/L`, `L*`, `P*`, `LG2*`, `CP*`, and `IVLN2*` drive logarithm and exponential polynomial stages.

## Control Flow
The function first handles zero exponent, one base, NaNs, integer classification for negative bases, infinities, roots, zeros, and huge exponents. Normal computation approximates `log2(|x|)` in high/low parts, multiplies by split `y`, checks overflow/underflow thresholds, then computes `2^(p_h+p_l)` and applies result sign.

## Dependencies
Uses `fabs`, `get_high_word`, `scalbn`, `sqrt`, `with_set_high_word`, `with_set_low_word`, and `i!`.

## Integration Points
Exported by `mod.rs`; tested directly in this file.

## Risks
Large special-case matrix and bit-level integer detection are fragile. The source includes duplicated-looking `if yisint == 1` text, worth scrutiny before edits.

## Test/Build Signals
Inline tests cover special cases, infinities, zero handling, and normal examples.

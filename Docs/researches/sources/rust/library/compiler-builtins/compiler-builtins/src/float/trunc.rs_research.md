# Research: sources/rust/library/compiler-builtins/compiler-builtins/src/float/trunc.rs

## Purpose
This module implements narrowing conversions from wider IEEE-754 floating types to narrower ones.

## Important APIs/Data Structures
The generic helper `trunc<F, R>` handles normal-range narrowing, NaN, overflow to infinity, underflow to denormal/zero, rounding masks, halfway detection, and sign propagation. Exported symbols include `__truncdfsf2`, f32/f64/f128-to-f16 variants, GNU half helpers, and f128-to-f32/f64 variants with PowerPC aliases.

## Control Flow
For normal destination-range values, it shifts down the source representation, subtracts exponent bias difference, and rounds to nearest-even. NaNs are converted to destination quiet NaNs with truncated payloads. Overflow produces destination infinity. Underflow builds a denormalized significand with sticky bits before rounding. The source sign is shifted into destination position at the end.

## Dependencies
It depends on `crate::support::{CastInto, Float, Int, MinInt}` and cfg attributes for ARM AAPCS, Apple f16 return ABI, f16/f128, and PowerPC aliases.

## Integration Points
Compiler soft-float narrowing casts use these runtime symbols. `builtins-test/tests/conv.rs` validates them against native/apfloat conversion.

## Risks
Underflow rounding, sticky-bit construction, NaN payload truncation, and overflow boundary comparisons are high-risk. The generic casts use lossy conversions in controlled places; changing widths can break assumptions.

## Test/Build Signals
`conv.rs` truncation tests fuzz source floats and compare exact destination representations for enabled type pairs.

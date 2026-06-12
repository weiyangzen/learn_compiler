# Research: sources/rust/library/compiler-builtins/compiler-builtins/src/float/extend.rs

## Purpose
This module implements widening conversions from narrower IEEE-754 floating types to wider ones.

## Important APIs/Data Structures
The generic helper `extend<F, R>` handles normal, NaN/infinity, denormal, zero, and sign propagation. Exported symbols include `__extendsfdf2`, f16-to-f32/f64/f128 variants, GNU half helpers, and f32/f64-to-f128 variants with PowerPC aliases.

## Control Flow
For normal inputs, it shifts significand/exponent fields and rebiases the exponent. For NaN/infinity, it builds destination infinity and maps quiet/signaling payload bits into the larger payload field. For denormals, it renormalizes by leading-zero count and computes an adjusted exponent. Finally it shifts the source sign into the destination sign position.

## Dependencies
It depends on `crate::support::{CastInto, Float, Int, MinInt}` and target/feature cfg attributes for f16/f128, ARM AAPCS, Apple f16 ABI, and PowerPC aliases.

## Integration Points
Conversion tests in `builtins-test/tests/conv.rs` validate these symbols. Compiler codegen uses them for soft-float widening casts.

## Risks
NaN payload preservation and denormal renormalization are easy to regress. f16 and f128 availability varies by target, so cfgs must match actual language/runtime support.

## Test/Build Signals
`conv.rs` extension tests compare exact destination representations for enabled type pairs.

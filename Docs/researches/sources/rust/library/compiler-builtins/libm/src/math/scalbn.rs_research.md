# Research: sources/rust/library/compiler-builtins/libm/src/math/scalbn.rs

## Purpose
Implements `scalbn` family: multiply a floating value by `2^n`.

## Important APIs/Data Structures
Public APIs include `scalbnf`, `scalbn`, and cfg-gated `scalbnf16`/`scalbnf128`.

## Control Flow
Each function delegates to `super::generic::scalbn(x, n)`.

## Dependencies
Uses generic scaling and support traits in tests.

## Integration Points
Exported by `mod.rs`; used by `ldexp.rs`, `pow.rs`, `powf.rs`, and argument-reduction support.

## Risks
Since many files delegate to `scalbn`, generic semantics for signed zero, infinity, NaN, overflow, and underflow are shared risk points.

## Test/Build Signals
Inline spec tests cover zeros, `n=0`, infinities, and NaNs for enabled float widths.

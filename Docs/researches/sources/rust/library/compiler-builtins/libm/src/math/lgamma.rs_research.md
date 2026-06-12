# Research: sources/rust/library/compiler-builtins/libm/src/math/lgamma.rs

## Purpose
Provides the f64 non-reentrant `lgamma` API returning only `log(|Gamma(x)|)`.

## Important APIs/Data Structures
Public API is `lgamma(x: f64) -> f64`.

## Control Flow
The function delegates to `lgamma_r(x)` and returns tuple element `.0`, discarding the sign of gamma.

## Dependencies
Imports `lgamma_r` from the same module namespace.

## Integration Points
Exported by `mod.rs`; consumers needing sign should call `lgamma_r` instead.

## Risks
All numerical behavior and domain handling live in `lgamma_r.rs`. This wrapper intentionally drops `signgam`, which is correct for `lgamma` but unsuitable for code needing the gamma sign.

## Test/Build Signals
No inline tests. Optional `assert_no_panic` is present.

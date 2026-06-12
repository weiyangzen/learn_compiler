# Research: sources/rust/library/compiler-builtins/libm/src/math/remainderf.rs

## Purpose
Implements f32 IEEE-style remainder as a wrapper over `remquof`.

## Important APIs/Data Structures
Public API is `remainderf(x: f32, y: f32) -> f32`.

## Control Flow
Calls `super::remquof(x, y)` and returns only the remainder.

## Dependencies
Depends on `remquof`.

## Integration Points
Exported by `mod.rs`; f32 counterpart to `remainder.rs`.

## Risks
Remainder semantics are delegated. Changes to quotient handling in `remquof` can alter this wrapper even though it discards the quotient.

## Test/Build Signals
No inline tests. Optional `assert_no_panic` is present.

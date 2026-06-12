# Research: sources/rust/library/compiler-builtins/libm/src/math/remainder.rs

## Purpose
Implements f64 IEEE-style remainder as a quotient-discarding wrapper.

## Important APIs/Data Structures
Public API is `remainder(x: f64, y: f64) -> f64`.

## Control Flow
Calls `super::remquo(x, y)` and returns the remainder component.

## Dependencies
Depends on `remquo`.

## Integration Points
Exported by `mod.rs`; shares implementation with quotient-producing `remquo`.

## Risks
All numerical behavior comes from `remquo.rs`, including its TODO about quotient increment correctness. This wrapper will inherit any remainder bug there.

## Test/Build Signals
No inline tests. Optional `assert_no_panic` is present.

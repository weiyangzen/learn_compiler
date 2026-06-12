# Research: sources/rust/library/compiler-builtins/libm/src/math/lgammaf.rs

## Purpose
Provides the f32 non-reentrant `lgammaf` wrapper.

## Important APIs/Data Structures
Public API is `lgammaf(x: f32) -> f32`.

## Control Flow
Delegates to `lgammaf_r(x)` and returns only the value part of the tuple.

## Dependencies
Imports `lgammaf_r`.

## Integration Points
Exported by `mod.rs`; mirrors `lgamma.rs` for f32.

## Risks
Drops sign information intentionally. Numerical and domain behavior is inherited from `lgammaf_r.rs`.

## Test/Build Signals
No inline tests. Optional `assert_no_panic` is present.

# Research: sources/rust/library/compiler-builtins/libm/src/math/ldexp.rs

## Purpose
Implements `ldexp` family wrappers that multiply by powers of two through `scalbn`.

## Important APIs/Data Structures
Public APIs include `ldexpf`, `ldexp`, and cfg-gated `ldexpf16`/`ldexpf128`.

## Control Flow
Each function immediately forwards `(x, n)` to the matching `scalbn*` implementation.

## Dependencies
Uses `super::scalbnf16`, `scalbnf`, `scalbn`, and `scalbnf128` through direct calls.

## Integration Points
Exported from `mod.rs`; provides C/POSIX-compatible naming over the shared scaling implementation.

## Risks
Behavior is entirely delegated, so regressions are most likely if `scalbn` semantics change. Feature gating must stay aligned with `scalbn.rs`.

## Test/Build Signals
No inline tests. Optional `assert_no_panic` annotations are present.

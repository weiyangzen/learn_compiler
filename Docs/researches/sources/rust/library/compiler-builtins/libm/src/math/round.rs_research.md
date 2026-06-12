# Research: sources/rust/library/compiler-builtins/libm/src/math/round.rs

## Purpose
Implements `round` family: round to nearest integer with ties away from zero.

## Important APIs/Data Structures
Public APIs include `roundf`, `round`, and cfg-gated `roundf16`/`roundf128`.

## Control Flow
Each function forwards to `generic::round(x)`.

## Dependencies
Uses `super::generic`.

## Integration Points
Exported by `mod.rs`; provides C-compatible `round*` APIs.

## Risks
All behavior depends on the shared generic implementation. Tie-away-from-zero semantics must not be confused with `rint`/`roundeven` tie-even behavior.

## Test/Build Signals
Inline tests cover signed zero, infinities, fractional values, tie cases, and large already-integral thresholds for available float widths.

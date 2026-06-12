# Research: sources/rust/library/compiler-builtins/libm/src/math/roundeven.rs

## Purpose
Implements IEEE 754 round-to-integral ties-to-even APIs.

## Important APIs/Data Structures
Public APIs include `roundevenf`, `roundeven`, and cfg-gated `roundevenf16`/`roundevenf128`.

## Control Flow
Each function delegates to the corresponding `rint*` function.

## Dependencies
Uses `super::rintf16`, `rintf`, `rint`, and `rintf128`.

## Integration Points
Exported by `mod.rs`; intentionally reuses the `rint` implementation.

## Risks
The file notes `roundeven` should not raise `FE_INEXACT`, while `rint` status behavior is tested in `rint`. Any future status-sensitive environment should re-check this assumption.

## Test/Build Signals
No local tests; comments state it is tested in the `rint` module.

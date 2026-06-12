# Research: sources/rust/library/compiler-builtins/libm/src/math/rint.rs

## Purpose
Implements `rint` family: round to nearest integer with ties to even.

## Important APIs/Data Structures
Public APIs include `rintf`, `rint`, and cfg-gated `rintf16`/`rintf128`. They return the rounded value, while tests inspect `generic::rint_status`.

## Control Flow
Each function optionally dispatches to architecture implementations via `select_implementation!`; otherwise it returns `generic::rint_status(x).val`.

## Dependencies
Uses `super::generic` and architecture selection macros.

## Integration Points
Exported by `mod.rs`; `roundeven.rs` delegates to these functions.

## Risks
Architecture-specific paths must match generic tie-even behavior and status effects. `roundeven` depends on Rust assuming ties-to-even rounding mode.

## Test/Build Signals
Inline tests cover zeros, infinities, tie cases, inexact status, and precision-boundary values for enabled float widths.

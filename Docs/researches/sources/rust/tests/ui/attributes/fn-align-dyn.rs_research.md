# Research: sources/rust/tests/ui/attributes/fn-align-dyn.rs

## Purpose
This run-pass UI test exercises attribute parsing, placement, validation, expansion, or diagnostics in `sources/rust/tests/ui/attributes/fn-align-dyn.rs`. It enables `rustc_attrs, fn_align`.

## Important APIs/Data Structures
Named items and implementation surfaces: `foo`, `foo1`, `main`, `Test`.
Attributes and feature gates: `feature`, `rustc_align`.

## Control Flow
Observed control-flow and semantic triggers: `macros or macro expansion`.
Inline diagnostics/signals: There are no inline `//~` diagnostics, so success or failure is primarily encoded by directives and compile-test defaults.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: `run-pass`, `ignore-wasm32 aligning functions is not currently supported on wasm (#143368)`, `ignore-backends: gcc`.

## Integration Points
This file connects to nightly feature gating.

## Risks
Key maintenance risks: attribute parser and validation changes can affect both acceptance and error recovery.

## Test/Build Signals
Signals visible from the source: 20 source lines; 0 `async` tokens; 0 `.await` tokens; 4 attribute lines; 0 inline diagnostic markers.

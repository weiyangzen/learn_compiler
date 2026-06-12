# Research: sources/rust/tests/ui/async-await/return-type-notation/supertrait-bound.rs

## Purpose
This check-pass UI test exercises return type notation around async trait methods and future bounds in `sources/rust/tests/ui/async-await/return-type-notation/supertrait-bound.rs`. It enables `return_type_notation`.

## Important APIs/Data Structures
Named items and implementation surfaces: `stream`, `main`, `IntFactory`, `SendIntFactory`.
Attributes and feature gates: `feature`.

## Control Flow
Observed control-flow and semantic triggers: `trait implementations`, `generic/lifetime constraints`.
Inline diagnostics/signals: There are no inline `//~` diagnostics, so success or failure is primarily encoded by directives and compile-test defaults.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: `check-pass`.

## Integration Points
This file connects to nightly feature gating.

## Risks
Key maintenance risks: attribute parser and validation changes can affect both acceptance and error recovery.

## Test/Build Signals
Signals visible from the source: 10 source lines; 0 `async` tokens; 0 `.await` tokens; 1 attribute lines; 0 inline diagnostic markers.

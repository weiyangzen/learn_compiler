# Research: sources/rust/tests/ui/async-await/drop-track-field-assign.rs

## Purpose
This build-pass UI test exercises core async/await parsing, lowering, type checking, or diagnostics in `sources/rust/tests/ui/async-await/drop-track-field-assign.rs`.

## Important APIs/Data Structures
Named items and implementation surfaces: `handle`, `send_element`, `parse`, `parse_info`, `main`, `InfoResult`, `Agent`, `Element`, `impl Agent`.
Attributes and feature gates: `allow`, `derive`.

## Control Flow
Observed control-flow and semantic triggers: ``async fn` bodies`, ``.await` suspension points`, `trait implementations`.
Inline diagnostics/signals: There are no inline `//~` diagnostics, so success or failure is primarily encoded by directives and compile-test defaults.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: `edition:2021`, `build-pass`.

## Integration Points
This file connects to edition-specific parser or lint behavior.

## Risks
Key maintenance risks: async lowering changes can alter captured state, auto traits, or future layout; attribute parser and validation changes can affect both acceptance and error recovery.

## Test/Build Signals
Signals visible from the source: 43 source lines; 2 `async` tokens; 1 `.await` tokens; 2 attribute lines; 0 inline diagnostic markers.
